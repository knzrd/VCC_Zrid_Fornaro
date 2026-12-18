
## **ÉTAPE 1 :**

**1. Expliquez, avec vos propres mots, ce qu’est une machine virtuelle.**

Une machine virtuelle est une représentation logicielle d'une machine. Celle-ci s'exécute sur une machine physique. Elle dispose de ses propres ressources matérielles virtuelles, ce qui lui permet d'exécuter ses propres applications et son propre OS.

**2. Citez deux avantages de la virtualisation dans un environnement professionnel.**

Deux avantages de la virtualisation dans un environnement professionnel sont :

- La possibilité d'isoler ses applications et ses environnements tout en utilisant la même machine physique.
- Une optimisation des ressources (meilleure utilisation des ressources matérielles, ce qui peut conduire à une moindre consommation d'énergie).

**3. Quelle différence existe-t-il entre travailler directement sur votre ordinateur et travailler dans une machine virtuelle?**

La principale différence entre une machine virtuelle et une machine physique est que la machine physique a un OS qui utilise directement les ressources matérielles, tandis que la machine virtuelle a un OS qui utilise des ressources virtualisées par un hyperviseur.

Les machines virtuelles offrent également une plus grande flexibilité. Il est possible de créer, supprimer ou modifier les machines virtuelles sans affecter directement le système hôte. De même, il est possible de conserver un état particulier d'une machine virtuelle à l'aide d'un snapshot. Ceci facilite notamment les tests et les expérimentations.


## **ÉTAPE 2 :**

**1. Expliquez, avec vos propres mots, ce qu’est un conteneur Docker.**

Un conteneur Docker est un environnement d'exécution isolé (par défaut, les processus d'un conteneur ne peuvent pas voir les processus d'un autre) qui peut tourner sur une machine virtuelle ou physique. Un conteneur est créé à partir d'une image Docker. Il partage le noyau de l'OS de la machine hôte et ne dispose pas de son propre matériel virtualisé.

**2. Quelle différence fondamentale existe entre une machine virtuelle et un conteneur?**

Une machine virtuelle a son propre OS et ses propres ressources matérielles virtuelles, alors qu'un conteneur partage le noyau de l'OS de la machine hôte. Un conteneur est donc plus léger qu'une machine virtuelle et peut notamment être déployé sur celle-ci.

**3. Pourquoi les conteneurs sont-ils particulièrement adaptés au déploiement d’applications dans le Cloud?**

Les conteneurs sont particulièrement adaptés au déploiement d'applications dans le Cloud car ils permettent la reproductibilité et la portabilité. Il est ainsi possible de déployer une même application dans différents environnements compatibles, ce qui répond notamment au besoin de flexibilité du Cloud. De plus, les conteneurs sont beaucoup plus légers que les machines virtuelles, ce qui facilite leur déploiement à grande échelle.

## **ÉTAPE 3 :**

**1. Pourquoi un Dockerfile est-il préférable à la configuration manuelle d’un conteneur?**

Un Dockerfile permet de décrire les différentes étapes nécessaires à la construction d'une image Docker. Il est donc plus facile de reproduire un même environnement à grande échelle, ce qui représente un gain de temps et réduit le risque d'erreurs.

**2. Quelle différence existe entre une image Docker et un conteneur Docker?**

La différence entre une image et un conteneur Docker réside dans leur nature. Une image Docker est un modèle reproductible de l'environnement, tandis qu'un conteneur est une instance de cette image. La commande `docker run` permet de créer et de démarrer un conteneur à partir d'une image Docker.


## **ÉTAPE 4 :**

**1. Pourquoi Docker Compose est-il préférable au lancement manuel de plusieurs conteneurs?**

Docker Compose est préférable au lancement manuel de plusieurs conteneurs car il permet de gérer leur lancement et leurs dépendances. Si on a plusieurs conteneurs pour une même application, on peut tous les démarrer ou les arrêter à l'aide d'une seule commande. Cela représente un gain de temps et facilite le déploiement de l'application.

**2. Quel est le rôle du fichier "docker-compose.yml"?**

Le fichier `docker-compose.yml` décrit les services qui composent l'application ainsi que leur configuration (images, ports, réseaux, volumes, dépendances,...). Il permet à Docker Compose de gérer le lancement des conteneurs.

**3. Dans quels cas Docker Compose pourrait-il montrer ses limites?**

Docker Compose pourrait montrer ses limites si on a des conteneurs qui s'exécutent sur des machines différentes mais qu'on cherche à orchestrer. En effet, Docker Compose est principalement conçu pour gérer des conteneurs sur une seule machine. Pour orchestrer des conteneurs sur plusieurs machines, on pourrait notamment utiliser Kubernetes.
