# Troubleshooting DNS EX2

    Auteur(s) : Noah Vandenede
    Date : 27/11/2026
    Usage des IAGs : /


## 1. Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. 

<img width="957" height="661" alt="image" src="https://github.com/user-attachments/assets/a9fa303e-4ea9-4331-b974-da756a7a58c3" />

sur le poste direction, la commande dig woody.lab renvoie NXDOMAIN alors que normalement elle devrai renvoyer 192.168.0.4

## 2. Collecte des symptômes
Apres un ping et dig sur direction ping -c 3 8.88.8 recoit des reponse et le dig sur google.com renvoie noerror, se qui confirme que le reseaux et le rsolveur fonctionner pour internet. Mais apres un dig woodytoys.lab on appercois qu'il renvoie un nxdomain. la reponse vient donc d'internet et pas de notre serveur soa ce qu'il n'est effectivement pas normale et ce n'est pas se qui est attendue
<img width="1282" height="313" alt="image" src="https://github.com/user-attachments/assets/0f5735cb-e468-4f17-9a20-8c838c2d0644" />
<img width="1407" height="319" alt="image" src="https://github.com/user-attachments/assets/6a07898f-2703-40de-a5f9-32f2c9da824f" />

sur soa named ecoute que sur 127.0?0.1:53 cela veut dire qu'il ne recois aucune requete venant du reseaux alors que le resolver marche correctement
<img width="1363" height="613" alt="image" src="https://github.com/user-attachments/assets/66995471-2c4e-4574-ac74-da264667eff4" />

logs de named : sur sea le log affiche que "listening on interface lo, 127.0.0.1#53" sans aucune ligne pour eth0 ca confime que named n'ecoute pas le reseaux

wireshark : on apercoit que sur le lien direction-switch avec un filtre dns la reponse quon obtient est "no such name"
on voit aussi que sur le lien entre le soa et le witch le paquet arrive mais aucun service ne l'ecoute carle resolveur envoie la requete et le soa repond par un icpm "port unreachable"

<img width="988" height="358" alt="image" src="https://github.com/user-attachments/assets/8f4d85f1-1869-4331-b16f-b67aa60a4091" />

<img width="1005" height="358" alt="image" src="https://github.com/user-attachments/assets/3171771b-e2b3-4556-88a8-1c07eb4f2aab" />


## 3. Identification et description du problème
le reseaux fonctionne donc bien mais le dns de soa marche que en local sur 127.0.0.1 donc a cause de sa le resolver ne peut pas lui demander  les nom en woodytoys.lab. vu qu'il n'est pas en foward only il va rechercher ces nom sur internet c'est pourquioi on voit le nxdomain
la ligne 8 contient listen-on {127.0.0.1;
<img width="1242" height="586" alt="image" src="https://github.com/user-attachments/assets/55741b02-437d-4a5f-8668-159b0c690234" />
il manque le forward only;
<img width="747" height="538" alt="image" src="https://github.com/user-attachments/assets/89fd578a-e9dc-4860-b6e8-1c7bbe5caa03" />


## 4. Proposition de solution
Il faut donc sur soa remplacer la ligne 8 par un listen-on { any;
Et ajouter sur le resolver un forward only.
ensuite verifier la configuration et pour finir la redemarer sur les deux server
le dig www.woodytoys.lab renvoie bien NoERROR
<img width="1251" height="96" alt="image" src="https://github.com/user-attachments/assets/010e5b2a-a5fd-4187-9848-828fbaccf2b0" />
et le ping fonctionne correctement
<img width="1444" height="319" alt="image" src="https://github.com/user-attachments/assets/23a58dfb-b420-49ef-bd3b-530676355cc5" />

