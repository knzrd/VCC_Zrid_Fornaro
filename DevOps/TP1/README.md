
**Étape 1**

1. Quel est le rôle de VM-K8s dans l’architecture mise en place ? Quelle est la différence entre cette machine et les nœuds workers ?

   Le rôle de VM-K8s dans l'architecture mise en place est celui de master. Un master maintient l'état du cluster, surveille son fonctionnement et prend les décisions de déploiement. Les workers, eux, ne participent pas au contrôle du cluster, ils exécutent les applications.

2. Pourquoi le Docker Registry et le master Kubernetes sont-ils installés sur deux VMs différentes ?

   Le Docker Registry et le master Kubernetes sont installés sur deux VMs différentes car cela permet de les isoler du point de vue de la sécurité et de la maintenance. Dans la suite du TP par exemple, on a notre Registry qui est "insecure", soit accessible en HTTP sans TLS. On souhaite donc l'isoler du master. La séparation sur deux VMs nous permet également d'avoir une meilleure gestion du stockage car le Docker Registry contient des images Docker qui peuvent prendre beaucoup de place.

3. Le script d’installation vous a permis d’installer Kubernetes sans exécuter manuellement toutes les commandes nécessaires. Citez les opérations importantes réalisées par le script master et expliquez très brièvement en quoi elles sont nécessaires au fonctionnement du cluster.

   Les opérations importantes sont :

   - **Désactivation du swap** : cela permet à Kubernetes de mieux gérer les ressources mémoire des pods.
   - **Configuration des modules et paramètres réseau** : cela permet de préparer le réseau pour la communication entre les conteneurs (on active notamment l'IP forwarding et on configure les paramètres de bridge).
   - **Installation de containerd** : c'est le moteur d'exécution qui nous permet de lancer et de gérer les conteneurs.
   - **Installation de Kubernetes** : installation des outils nécessaires au fonctionnement et à la gestion du cluster (kubelet, kubeadm et kubectl).
   - **Initialisation du cluster** : initialisation du Control Plane et création des composants importants du cluster.
   - **Configuration de kubectl** : permet à l'utilisateur d'administrer le cluster.
   - **Génération de la commande join** : génère la commande qui permet aux workers de rejoindre le cluster Kubernetes.


**Étape 2**

1. Quel est le rôle d’un Deployment dans Kubernetes ? Pourquoi ne déploie-t-on pas directement un Pod ?

   Le rôle d'un Deployment dans Kubernetes est de déclarer l'état souhaité, notamment le nombre de réplicas. Cela nous permettra de conserver l'état souhaité en comparant l'état réel du cluster avec celui-ci. Il sera donc possible d'ajuster l'état réel afin qu'il corresponde à celui souhaité.

   On ne déploie pas directement un Pod car celui-ci est éphémère. S'il disparaît, il ne sera pas automatiquement recréé. On pourrait donc avoir un état différent de celui souhaité.

2. Quelle est la différence entre une image Docker, un Pod et un Deployment ? Comment les 3 sont-ils liés ?

   - **Pod :** plus petite unité déployable dans Kubernetes. Il contient un ou plusieurs conteneurs qui ont la garantie d'être co-localisés sur une même machine et peuvent partager certaines ressources (réseau, espace de stockage…). Dans notre architecture, les pods se trouvent au sein des workers et chacun d'entre eux possède sa propre adresse IP dans le cluster. Les pods sont créés par Kubernetes à partir de la configuration du Deployment.

   - **Deployment :** déclaration du nombre de réplicas (pods) et de l'état souhaité en YAML. Celui-ci permet à Kubernetes de comparer l'état réel du cluster avec l'état déclaré afin de le corriger si besoin (exemple : disparition d'un Pod -> création d'un nouveau Pod).

   - **Image Docker :** un paquet immuable (en lecture seule) construit à partir d'un Dockerfile. Il contient l'application, ses dépendances et l'environnement nécessaire pour l'exécuter. Une image ne tourne pas par elle-même : elle sert de modèle pour créer des conteneurs. Dans une architecture Kubernetes, on retrouve ces conteneurs au sein des Pods.

   Le Deployment indique donc à Kubernetes quels pods créer et à partir de quelles images Docker les conteneurs de ces pods doivent être créés.

3. Expliquez le principe de réconciliation. Quelle composante Kubernetes est responsable de ce comportement ?

   Le principe de réconciliation désigne un comportement de Kubernetes qui consiste en la comparaison de l'état souhaité et de l'état réel, puis en la correction de l'état réel afin qu'il corresponde à l'état souhaité. Les contrôleurs du Controller Manager sont responsables de ce comportement.


**Étape 3**

1. Pourquoi ne peut-on pas simplement utiliser l’adresse IP du Pod calculator-calc pour permettre à un utilisateur d’accéder à l’application ?

   On ne peut pas simplement utiliser l'adresse IP du Pod calculator-calc pour permettre à un utilisateur d'accéder à l'application car le Pod est éphémère. Si celui-ci est supprimé puis recréé, son adresse IP peut changer. Il est donc nécessaire d'utiliser un Service Kubernetes pour avoir un point d'accès stable à l'application.

2. Comment Kubernetes sait-il que le Service calculator-calc doit transmettre les requêtes au Pod de calculator-calc ?

   Kubernetes sait que le Service calculator-calc doit transmettre les requêtes au Pod de calculator-calc car on indique dans le fichier YAML du Service un selector qui correspond au label attribué aux pods dans le Deployment.

3. Quelle est la différence entre le port exposé, le port cible et le NodePort utilisés dans votre architecture ?

   Le port exposé (port) est le port sur lequel on peut accéder au Service Kubernetes. Le port cible (targetPort) est le port du Pod vers lequel une requête est envoyée. Le NodePort est le port exposé sur les nœuds qui permet d'accéder à une application depuis l'extérieur du cluster.

   Dans notre architecture, pour calc-service, le port exposé et le port cible sont tous les deux égaux à 80. Le NodePort est quant à lui attribué par Kubernetes.


**Étape 4**

1. Pourquoi les quatre microservices utilisent-ils un port de type ClusterIP, tandis que calc-service utilise un port de type NodePort ?

   Les quatre microservices (backend) utilisent un Service de type ClusterIP car on veut qu'ils ne soient accessibles qu'au sein du cluster. Calc-service (frontend) doit être accessible depuis l'extérieur du cluster, il a donc besoin d'un Service de type NodePort.

2. Comment Kubernetes permet-il au frontend de contacter le backend sans connaître l’adresse IP du Pod ?

   Kubernetes permet au frontend de contacter le backend sans connaître l'adresse IP du Pod car il utilise directement le nom du Service. Le DNS interne de Kubernetes joue le rôle d'un annuaire et permet de retrouver l'adresse IP du Service à partir de son nom. Le Service transmet ensuite la requête au Pod correspondant.

   En effet, comme on peut supprimer des Pods et devoir les recréer avec des adresses IP différentes, il est important de pouvoir y accéder sans connaître directement leur adresse IP.

3. On propose de configurer le frontend avec l’adresse IP actuelle des Pods backend (sum, sub...), par exemple "http://10.x.x.x:<PORT>". Pourquoi cette solution n’est-elle pas adaptée à Kubernetes ?

   Cette solution n'est pas adaptée à Kubernetes car avec le comportement de réconciliation, si un Pod est supprimé, il sera recréé mais potentiellement avec une adresse IP différente. Le frontend ne pourra donc plus le contacter avec l'ancienne adresse IP.




