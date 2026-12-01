## ETAPE 1

Lors du TP1, nous avons vu que Calculator était composée de cinq services. Comme nous sommes limités à un conteneur par VM, nous avons choisi de créer cinq VM.

Calc-service reçoit les requêtes des utilisateurs et fait appel aux autres services. Nous avons donc choisi le flavor insa-small pour celui-ci et insa-tiny pour les autres. Cela représente au total six vCPU et cinq Go de RAM, ce qui respecte les contraintes du TP.

Les services devant communiquer entre eux, toutes les VM seront dans le même réseau privé. Seule la VM de calc-service aura une IP flottante puisqu'elle est destinée aux utilisateurs. Le routeur routerdefault permettra de relier le réseau privé au réseau externe et les groupes de sécurité permettront de contrôler les communications.

<img width="942" height="652" alt="architecture_TP3 drawio" src="https://github.com/user-attachments/assets/a931c50b-8e3f-4f9a-b6bc-45435546c8b6" />

 ## ETAPE 2

**1. Quels sont les différents rôles de la VM connectée à Internet dans votre architecture ?**

La VM connectée à Internet sert de proxy SSH grâce à son adresse IP flottante, ce qui permet d'accéder aux autres VM contenant les services internes.

Elle héberge également le service Calculator, qui est le seul service auquel le client a besoin d'accéder. Elle communique avec les différentes VM via le réseau privé afin d'effectuer les opérations demandées par le client.

**2. Quels avantages apporte ce déploiement par rapport à une exécution de tous les services sur une seule machine ?**

Les avantages de ce déploiement sont :

- Une meilleure sécurité et isolation des services, car on ne donne au client accès qu'au service dont il a besoin.
- Une meilleure répartition des ressources, puisque les ressources nécessaires sont attribuées à chaque VM. Cela limite le risque qu'un service monopolise les ressources des autres.
- Une meilleure isolation des pannes : si une VM tombe en panne, les autres peuvent continuer à fonctionner.
- La possibilité de redimensionner chaque VM indépendamment selon les besoins du service qu'elle héberge.

Notre architecture permet également de n'utiliser qu'une seule IP flottante malgré la présence de cinq VM.
