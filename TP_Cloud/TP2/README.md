ETAPE 1

1. Quel est le rôle d’un réseau privé dans une infrastructure Cloud ? D’un routeur externe ?

Le rôle d'un réseau privé dans une infrastructure Cloud est de permettre un accès à une seule organisation et le non partage de ressources avec l'extérieur. Le routeur externe permet d'avoir un point d'accès vers l'infrastructure Cloud.

2. Pourquoi un fournisseur Cloud propose-t-il autant de catégories de ressources différentes ?

Un fournisseur Cloud propose autant de catégories de ressources différentes pour permettre une flexibilité et répondre à une demande plus importante/variée.

3. En observant la topologie générée par OpenStack, expliquez le chemin emprunté par un paquet réseau envoyé depuis l’extérieur vers une machine virtuelle sur net-discovery.

![alt text](topologie.png)
EN observant la topologie générée par OpenStack, on remarque qu'un paquet réseau envoyé depuis l'extérieur vers une machine virtuelle sur net-discovery empreunte le chemin suivant: 
- Emprunte le routeur pour accèder au réseau 192.168.10.1 (l'addresse du réseau net-discovery au niveau du routeur)
- Accès au réseau 192.168.10.0/24 (net-discovery)
- Accès à la machine virtuelle (vm-discovery) par l'adresse 192.168.10.187

ETAPE 2

1. Quelles sont les étapes nécessaires pour pouvoir se connecter en SSH à une nouvelle machine virtuelle OpenStack depuis la machine hôte ?

Les étapes nécessaires pour pouvoir se connecter en SSH à une nouvelle machine virtuelle OpenStack depuis la machine hôte sont:
- L'association d'une IP flottante (soit son adresse IP publique fournie par la plateforme) à la machine virtuelle 
- Se connecter à l'aide de ssh en utilisant la clé SSH associant la machine virtuelle à la machine hôte et l'adresse IP flottante via la commande: 
*ssh -i vm-discovery-key.pem <login>@<IP_FLOTTANTE>*

2. Quel est le rôle de l’adresse IP privée, de l’adresse IP flottante et des Groupes de Sécurité dans cette connexion ?
- l'adresse IP privée est l'adresse IP de la machine virtuelle.
- l'adresse IP flottante donne une adresse IP publique fournie par la plateforme à la machine virtuelle. Elle lui permet d'être accessible depuis Internet.
- Les groupes de Sécurité permet d'indiquer l'accès à la machine virtuelle ou depuis la machine virtuelle et avec quelles méthodes.

3. Pourquoi OpenStack distingue-t-il une adresse IP privée d’une IP flottante publique, plutôt que d’attribuer directement une adresse publique à chaque machine virtuelle ?

On n'attribue pas directement une adresse publique à chaque machine virtuelle car elles ne sont nécessaires que quand la machine virtuelle doit être accessible depuis Internet. 

De même, si sur le même réseau on a plusieurs machines virtuelles on n'a besoin d'accéder à une seule depuis Internet pour accéder à toute. Donc une seule d'entre elles a besoin d'une adresse IP flottante.

ETAPE 3

1. Pourquoi les Security Groups sont-ils indispensables même lorsqu’une machine virtuelle possède une adresse IP publique ?

Les Security Groups sont indispensables même lorsqu'une machine virtuelle possède une adresse IP publique car il faut y spécifier les règles d'accès. Une adresse IP publique n'implique pas un accès depuis toutes les machines de l'Internet, quelque soit le protocole.

2. Décrivez le chemin parcouru par une requête HTTP envoyée depuis votre ordinateur jusqu’à l’application hello-api exécutée sur votre machine virtuelle.

Le chemin parcouru par une requpete HTTP envoyé depuis notre ordinateur jusqu'à l'application hello-api exécutée sur notre machine virtuelle doit d'abord suivre les étapes expliquées (ETAPE 1 3.) puis accéder à la machine virtuelle depuis le port 5000.

ETAPE 4

1. Quelles différences existe-il entre une image officielle et un snapshot ?

La différence entre une image officielle et un snapshot c'est que le snapshot est instancié à partir d'un état à un moment donné d'une machine virtuelle. L'image officielle permet la création d'une machine virtuelle avec une configuration de base.

2. Quels avantages apporte le redimensionnement d’une machine virtuelle dans un environnement
Cloud ?

Les avantages du redimensionnement d'une machine virtuelle dans un environnement Cloud sont la flexibilité et l'adaptation de la machine en fonction de la modification des besoins. On n'a pas une machine figée.

3. Dans quels contextes un administrateur système préférera-t-il créer une nouvelle machine à
partir d’un snapshot plutôt que de repartir d’une image vierge ?

Un administrateur système préférera créer une nouvelle machine à partir d'un snapshot plutôt que de repartir d'une image vierge si on souhaite retrouver ou reproduire un environnement déjà configuré. Au lieu de tout recréer depuis le départ il peut dupliquer grâce aux snapshots.
