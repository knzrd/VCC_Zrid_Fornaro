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

## Étape 3

**1. Quels flux réseau sont nécessaires au fonctionnement de votre application ?**

Les flux nécessaires sont des flux TCP permettant les communications HTTP :

- Du client vers la VM frontend sur le port 50000, redirigé vers le port 80 du conteneur Calculator.
- Du frontend vers les différentes VM backend via le réseau privé sur les ports 50001, 50002, 50003 et 50004.

Les VM backend n'ont pas besoin de communiquer entre elles pour effectuer les calculs.

Les flux SSH (TCP sur le port 22) et ICMP sont également utiles pour l'administration des VM et les tests de connectivité.

**2. Pourquoi est-il préférable d’ouvrir uniquement les ports nécessaires plutôt que d’autoriser tout le trafic ?**

Pour des raisons de sécurité, il est préférable de ne donner accès qu'aux services nécessaires. Cela permet de limiter la surface d'attaque et d'éviter les accès non souhaités aux services internes.

**3. Pouviez-vous utiliser Docker Compose pour déployer les services sur toutes les VM en simultané ? Pourquoi ?**

Non, car Docker Compose permet de gérer plusieurs conteneurs sur un même hôte Docker, mais ne permet pas de répartir automatiquement les services sur plusieurs VM.

On pourrait plutôt utiliser un outil d'orchestration comme Kubernetes, que nous avons étudié en DevOps.

**Résultat des tests :**

Les tests locaux et les communications sur le réseau privé fonctionnent. Le calcul 2+3 renvoie bien le résultat 5. Cependant, l'accès au frontend via son IP flottante sur le port 50000 entraîne un timeout, malgré l'ouverture de ce port dans le groupe de sécurité.

Le TP ayant été réalisé à distance via MonTP INSA Toulouse, il est possible que ce problème soit lié aux restrictions réseau de cet environnement. Cette hypothèse n'a toutefois pas pu être confirmée.
