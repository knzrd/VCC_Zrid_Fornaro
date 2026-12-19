**Étape 1 :**

**1. Pourquoi est-il nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry ?**

Il est nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry car il doit publier les images construites sur VM-Registry (`docker push`) et transmettre à Kubernetes les instructions de déploiement (`kubectl apply`).

**2. Quel est le rôle de Jenkins dans la chaîne CI/CD ?**

Dans la chaîne CI/CD, Jenkins a le rôle d'orchestrateur du pipeline d'automatisation. Il permet d'automatiser l'enchaînement des différentes étapes de la CI/CD.

**Étape 2 :**

**1. Quelles opérations réalisées manuellement dans le TP1 ont été automatisées par Jenkins ?**

Les opérations réalisées manuellement dans le TP1 qui ont été automatisées par Jenkins sont la récupération du code source et la construction des images Docker. La construction des images peut désormais être déclenchée automatiquement lorsqu'une modification est réalisée sur le dépôt GitHub.

**2. Votre pipeline comporte plusieurs étapes. Que se passe-t-il si la construction de l’image calculator-sub échoue ?**

Si la construction de l'image calculator-sub échoue, le pipeline s'arrête et les étapes suivantes ne sont pas exécutées. On aura également l'affichage du message d'échec du pipeline comme indiqué dans le Jenkinsfile.

**3. Le Webhook GitHub est la méthode la plus utilisée en entreprise dans une chaîne CI. Quelles opérations devriez-vous faire pour la mettre en place dans votre architecture ?**

Afin de mettre en place le Webhook GitHub, il faut que GitHub puisse accéder à notre VM-Jenkins. Il faudrait donc soit configurer VM-K8s comme reverse proxy vers VM-Jenkins, soit attribuer à VM-Jenkins sa propre IP flottante et autoriser les connexions nécessaires. Il faudrait ensuite configurer le Webhook sur GitHub ainsi que le déclenchement du pipeline sur Jenkins.

**Étape 3 :**

**1. Pourquoi Jenkins doit-il disposer d’un accès à l’API Kubernetes ?**

Jenkins doit disposer d'un accès à l'API Kubernetes pour pouvoir déployer et mettre à jour notre application sur le cluster Kubernetes à l'aide de la commande `kubectl apply`.

**2. Quelles étapes du job Jenkins correspondent à la CI, et lesquelles correspondent à la CD ?**

Les étapes du job Jenkins qui correspondent à la CI sont celles de la récupération du code source depuis GitHub et de la construction des images Docker.

Celles qui correspondent à la CD sont celles utilisées pour publier les images dans le Registry et déployer l'application sur Kubernetes.

**3. Quel est le parcours d’une modification du code source depuis le "git push" jusqu’à l’application Calculator ? Pour chaque étape, indiquez l’outil ou la technologie qui intervient.**

- Le code source modifié est envoyé sur GitHub à l'aide de la commande `git push`.
- Jenkins détecte la modification grâce au Polling SCM (ou à un Webhook si celui-ci est configuré) et récupère le nouveau code source.
- Les images sont construites à l'aide de `docker build`.
- Les images sont publiées sur notre Registry à l'aide de `docker push`.
- Jenkins transmet les instructions de déploiement à Kubernetes à l'aide de `kubectl apply`.
- Lors de la création ou du renouvellement des pods, Kubernetes récupère les images depuis le Registry et exécute les conteneurs de l'application Calculator.
