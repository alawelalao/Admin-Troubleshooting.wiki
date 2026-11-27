# Troubleshooting DNS EX2

    Auteur(s) : Noah Vandenede
    Date : 27/11/2026
    Usage des IAGs : Utilisation de l'IA (Claude) pour la correction de l'orthographe et la mise en page seulement.


## 1. Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.

<img width="957" height="661" alt="image" src="https://github.com/user-attachments/assets/a9fa303e-4ea9-4331-b974-da756a7a58c3" />

Sur le poste direction, la commande `dig www.woodytoys.lab` renvoie `NXDOMAIN`, alors que normalement elle devrait renvoyer `192.168.0.4`.

## 2. Collecte des symptômes

Après un ping et un dig sur direction, `ping -c 3 8.8.8.8` reçoit des réponses et le `dig google.com` renvoie `NOERROR`, ce qui confirme que le réseau et le résolveur fonctionnent pour Internet.

Mais, après un `dig www.woodytoys.lab`, on aperçoit qu'il renvoie un `NXDOMAIN`. La réponse vient donc d'Internet et pas de notre serveur soa, ce qui n'est effectivement pas normal, et ce n'est pas ce qui est attendu.

<img width="1282" height="313" alt="image" src="https://github.com/user-attachments/assets/0f5735cb-e468-4f17-9a20-8c838c2d0644" />

<img width="1407" height="319" alt="image" src="https://github.com/user-attachments/assets/6a07898f-2703-40de-a5f9-32f2c9da824f" />

Sur soa, `named` n'écoute que sur `127.0.0.1:53`. Cela veut dire qu'il ne reçoit aucune requête venant du réseau, alors que le resolver marche correctement.

<img width="1363" height="613" alt="image" src="https://github.com/user-attachments/assets/66995471-2c4e-4574-ac74-da264667eff4" />

**Logs de named :** sur soa, le log affiche `listening on interface lo, 127.0.0.1#53`, sans aucune ligne pour `eth0`. Ça confirme que `named` n'écoute pas le réseau.

**Wireshark :** on aperçoit que, sur le lien direction-switch avec un filtre DNS, la réponse qu'on obtient est « No such name ».

On voit aussi que, sur le lien entre le soa et le switch, le paquet arrive mais aucun service ne l'écoute : le résolveur envoie la requête et le soa répond par un ICMP « port unreachable ».

<img width="988" height="358" alt="image" src="https://github.com/user-attachments/assets/8f4d85f1-1869-4331-b16f-b67aa60a4091" />

<img width="1005" height="358" alt="image" src="https://github.com/user-attachments/assets/3171771b-e2b3-4556-88a8-1c07eb4f2aab" />

## 3. Identification et description du problème
Le réseau fonctionne donc bien, mais le DNS de soa ne marche qu'en local, sur `127.0.0.1`. Donc, à cause de ça, le resolver ne peut pas lui demander les noms en `www.woodytoys.lab`.

Vu qu'il n'est pas en `forward only`, il va rechercher ces noms sur Internet. C'est pourquoi on voit le `NXDOMAIN`.

La ligne 8 contient `listen-on { 127.0.0.1;}` :

<img width="1242" height="586" alt="image" src="https://github.com/user-attachments/assets/55741b02-437d-4a5f-8668-159b0c690234" />

Il manque le `forward only;` :

<img width="747" height="538" alt="image" src="https://github.com/user-attachments/assets/89fd578a-e9dc-4860-b6e8-1c7bbe5caa03" />


## 4. Proposition de solution
Il faut donc, sur soa, remplacer la ligne 8 par un `listen-on { any;`.
Et ajouter, sur le resolver, un `forward only`.

Ensuite, vérifier la configuration et, pour finir, la redémarrer sur les deux serveurs.

Le `dig www.woodytoys.lab` renvoie bien `NOERROR` :

<img width="1251" height="96" alt="image" src="https://github.com/user-attachments/assets/010e5b2a-a5fd-4187-9848-828fbaccf2b0" />

Et le ping fonctionne correctement :

<img width="1444" height="319" alt="image" src="https://github.com/user-attachments/assets/23a58dfb-b420-49ef-bd3b-530676355cc5" />

