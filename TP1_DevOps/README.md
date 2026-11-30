Etape 1

1. Quel est le rôle de VM-K8s dans l’architecture mise en place ? Quelle est la différence entre cette machine et les nœuds workers ?
Le rôle WM-K8s dans l'architecture mise en place est celui de master. Cela signifie qu'il maintient l'état des clusters, réalise le monitoring et prend les décisions de déploiement. Les K8s workers eux ne participent pas au contrôle. Ils exécutent les applications. 


2. Pourquoi le Docker Registry et le master Kubernetes sont-ils installés sur deux VMs différentes ?

Le docker Registry qui nous sert à stocker les images dockers et le master Kubernetes qui s'occupe du contrôles sont installés sur deux VMs différentes. Cela s'explique par le fait qu'on a besoin d'isoler les deux pour des raisons de sécurité et de maintenance. Cela nous permet également d'avoir une meilleure gestion du stockage.


3. Le script d’installation vous a permis d’installer Kubernetes sans exécuter manuellement toutes les commandes nécessaires. Citez les opérations importantes réalisées par le script master et expliquez très brièvement en quoi elles sont nécessaires au fonctionnement du cluster.

Les opérations importantes sont: 
- desactivation du swap : cela nous permet de réaliser notre installation au sein de la RAM qui est plus rapide que le disque dur
- configuration des modules réseau: cela permet aux conteneurs de communiquer entre eux (on active l'IP forwarding et les règles de bridge)
- installation de containerd: c'est le moteur d'exécution qui nous permet le lancement et la gestion des containers
- installation de kubernetes : nécessaire pour gérer les pods et clusters
- initialisation du cluster: initialisation du control-plane et création des composants importants du cluster
- configuration de kubectl: permet à l'utilisateur d'administrer le cluster
- generation de la commande join: genere la commande qui permet au worker de rejoindre le cluster de kubernetes





Etape 2

1. Quel est le rôle d’un Deployment dans Kubernetes ? Pourquoi ne déploie-t-on pas directement un Pod ?

Pod isolé est éphémère et

2. Quelle est la différence entre une image Docker, un Pod et un Deployment ? Comment les 3 sont-ils liés ?

Pod : plus petite unité déployable dans Kubernetes
- Contient 1 ou plusieurs conteneurs qui ont la
garantie d’être co-localisés sur une même machine
et peuvent en partager les ressources (réseau,
espace de stockage…)
- 1 Pod = 1 adresse IP unique dans le cluster
- Créé via une description YAML

Deployment : déclaration du nombre de
replicas et de l’état souhaité (YAML)
- K8s compare en permanence l’état réel du
cluster avec l’état déclaré dans les
Deployments
- K8s adapte/corrige si besoin

Image Docker : un paquet immuable (en lecture seule) construit à partir d'un Dockerfile. Il contient l'application, ses dépendances et l'environnement nécessaire pour l'exécuter. Une image ne tourne pas par elle-même : elle sert de modèle pour créer des conteneurs.

3. Expliquez le principe de réconciliation. Quelle composante Kubernetes est responsable de ce comportement ?

controller-manager

Etape 3

1. Pourquoi ne peut-on pas simplement utiliser l’adresse IP du Pod calculator-calc pour permettre à un utilisateur d’accéder à l’application ?



2. Comment Kubernetes sait-il que le Service calculator-calc doit transmettre les requêtes au Pod de calculator-calc ?



3. Quelle est la différence entre le port exposé, le port cible et le NodePort utilisés dans votre architecture ?



Etape 4

1. Pourquoi les quatre microservices utilisent-ils un port de type ClusterIP, tandis que calc-service utilise un port de type NodePort ?

Pour nous: Nodeport sert a etre contacté depuis l'exterieur

2. comment Kubernetes permet-il au frontend de contacter le backend sans connaître l’adresse IP du Pod ?



3. On propose de configurer le frontend avec l’adresse IP actuelle des Pods backend (sum, sub...), par exemple "http ://10.x.x.x :<PORT>". Pourquoi cette solution n’est-elle pas adaptée à Kubernetes ?

