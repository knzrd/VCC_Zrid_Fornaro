Etape 1:
1. Pourquoi est-il nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry ?
Il est nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry car il doit publier les images sur la VM-Registry (docker build, docker push) et il doit indiquer à VM-K8s quand récupérer les images (kubectl apply)
2. Quel est le rôle de Jenkins dans la chaîne CI/CD ?
Dans la chaîne CI/CD, Jenkins a le rôle d'orchestrateur de  pipeline d'automatisation.

Etape 2:
1. Quelles opérations réalisées manuellement dans le TP1 ont été automatisées par Jenkins ?
Les opérations réalisées manuellement dans le TP1 qui ont été automamtisées par Jenkins sont le build à nouveau quand on a une modification réalisées sur GitHub.
2. Votre pipeline comporte plusieurs étapes. Que se passe-t-il si la construction de l’image
calculator-sub échoue ?
Si la construction de calculator-sub echoue on aura l'affichage 'CI: echec du pipeline" comme indiqué au niveau du Jenkins File
3. Le Webhook GitHub est la méthode la plus utilisée en entreprise dans une chaîne CI. Quelles
opérations devriez-vous faire pour la mettre en place dans votre architecture ? Afin de mettre en place le Webhook GitHub il faut que GitHub puisse accéder à notre VM-Jenkins. Il doit donc soit avoir les accès à notre VM-k8s qui sert de proxy à VM-Jenkins, ou alors il faut que VM-Jenkins ait sa propre IP Flottante pour être accessible depuis l'extérieur.

Etape 3:
1. Pourquoi Jenkins doit-il disposer d’un accès à l’API Kubernetes ?
Jenkins doit disposer d'un accès à l'API Kubernetes pour pouvoir deployer sur vm-k8s.
2. Quelles étapes du job Jenkins correspondent à la CI, et lesquelles correspondent à la CD ?
Les étapes de Jenkins qui correspondent à la CI sont celles de la récupération du code GitHub et celels qui correspondent à la CD sont celles utilisées pour mettre les images dans le registry et deployer les images sur Kubernetes.
3. Quel est le parcours d’une modification du code source depuis le "git push" jusqu’à l’application Calculator ? Pour chaque étape, indiquez l’outil ou la technologie qui intervient.
git push puis recuperation du code soit avec webhooks soit avec du polling SCM. Puis les images sont build et push sur notre registry puis on fait kubectl create et on deploi sur Kubernetes.
