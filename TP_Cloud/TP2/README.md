**ÉTAPE 1**

**1. Quel est le rôle d’un réseau privé dans une infrastructure Cloud ? D’un routeur externe ?**

Le rôle d'un réseau privé dans une infrastructure Cloud est de permettre la communication entre les ressources d'une même infrastructure tout en les isolant de l'extérieur. Le routeur externe permet de relier le réseau privé au réseau extérieur.

**2. Pourquoi un fournisseur Cloud propose-t-il autant de catégories de ressources différentes ?**

Un fournisseur Cloud propose autant de catégories de ressources différentes pour offrir une certaine flexibilité et répondre à des besoins plus variés.

**3. En observant la topologie générée par OpenStack, expliquez le chemin emprunté par un paquet réseau envoyé depuis l’extérieur vers une machine virtuelle sur net-discovery.**

![Topologie OpenStack](topologie.png)

En observant la topologie générée par OpenStack, un paquet réseau envoyé depuis l'extérieur vers une machine virtuelle sur net-discovery emprunte le chemin suivant :

- Le paquet est envoyé vers l'adresse IP flottante associée à la machine virtuelle.
- Il passe par le routeur qui relie le réseau extérieur au réseau privé. L'adresse du routeur sur net-discovery est 192.168.10.1.
- Il accède au réseau privé 192.168.10.0/24 (net-discovery).
- Il atteint la machine virtuelle (vm-discovery) à son adresse IP privée 192.168.10.187, si les règles de sécurité l'autorisent.

**ÉTAPE 2**

**1. Quelles sont les étapes nécessaires pour pouvoir se connecter en SSH à une nouvelle machine virtuelle OpenStack depuis la machine hôte ?**

Les étapes nécessaires pour pouvoir se connecter en SSH à une nouvelle machine virtuelle OpenStack depuis la machine hôte sont :

- L'association d'une paire de clés SSH à la machine virtuelle lors de sa création.
- L'association d'une IP flottante (adresse IP publique fournie par la plateforme) à la machine virtuelle.
- L'autorisation des connexions SSH (port TCP 22) dans les groupes de sécurité.
- La connexion à l'aide de SSH en utilisant la clé privée correspondante et l'adresse IP flottante via la commande : `ssh -i vm-discovery-key.pem ubuntu@<IP_FLOTTANTE>`.

**2. Quel est le rôle de l’adresse IP privée, de l’adresse IP flottante et des Groupes de Sécurité dans cette connexion ?**

- L'adresse IP privée est l'adresse IP de la machine virtuelle au sein du réseau privé.
- L'adresse IP flottante est une adresse IP publique fournie par la plateforme. Elle permet à la machine virtuelle d'être accessible depuis l'extérieur du réseau privé.
- Les groupes de sécurité permettent de définir les règles d'accès à la machine virtuelle et depuis celle-ci, notamment les protocoles, les ports et les adresses IP autorisés.

**3. Pourquoi OpenStack distingue-t-il une adresse IP privée d’une IP flottante publique, plutôt que d’attribuer directement une adresse publique à chaque machine virtuelle ?**

On n'attribue pas directement une adresse publique à chaque machine virtuelle car celle-ci n'est nécessaire que lorsque la machine virtuelle doit être accessible directement depuis l'extérieur. Cela permet également d'économiser les adresses IP publiques et de limiter l'exposition des machines virtuelles.

De même, si plusieurs machines virtuelles se trouvent sur le même réseau privé, on peut accéder à une seule d'entre elles depuis l'extérieur, puis accéder aux autres en passant par celle-ci. Une seule machine virtuelle a donc besoin d'une adresse IP flottante dans ce cas.

**ÉTAPE 3**

**1. Pourquoi les Security Groups sont-ils indispensables même lorsqu’une machine virtuelle possède une adresse IP publique ?**

Les Security Groups sont indispensables même lorsqu'une machine virtuelle possède une adresse IP publique car il faut y spécifier les règles d'accès. Une adresse IP publique n'implique pas que l'on souhaite autoriser l'accès depuis toutes les machines d'Internet, quels que soient le protocole et le port utilisés.

**2. Décrivez le chemin parcouru par une requête HTTP envoyée depuis votre ordinateur jusqu’à l’application hello-api exécutée sur votre machine virtuelle.**

Le chemin parcouru par une requête HTTP envoyée depuis notre ordinateur jusqu'à l'application hello-api exécutée sur notre machine virtuelle suit d'abord les étapes expliquées dans la question 3 de l'étape 1. La requête est envoyée vers l'adresse IP flottante de la machine virtuelle sur le port 5000. Si les règles de sécurité autorisent l'accès à ce port, la requête atteint l'application hello-api.

**ÉTAPE 4**

**1. Quelles différences existe-il entre une image officielle et un snapshot ?**

La différence entre une image officielle et un snapshot est que le snapshot est créé à partir de l'état du disque d'une machine virtuelle à un moment donné. L'image officielle permet la création d'une machine virtuelle avec une configuration de base, tandis que le snapshot permet de retrouver un environnement déjà configuré.

**2. Quels avantages apporte le redimensionnement d’une machine virtuelle dans un environnement Cloud ?**

Les avantages du redimensionnement d'une machine virtuelle dans un environnement Cloud sont la flexibilité et l'adaptation des ressources de la machine en fonction de l'évolution des besoins. On n'a donc pas une machine dont les ressources sont figées.

**3. Dans quels contextes un administrateur système préférera-t-il créer une nouvelle machine à partir d’un snapshot plutôt que de repartir d’une image vierge ?**

Un administrateur système préférera créer une nouvelle machine à partir d'un snapshot plutôt que de repartir d'une image vierge s'il souhaite retrouver ou reproduire un environnement déjà configuré. Au lieu de tout recréer depuis le départ, il peut dupliquer cet environnement grâce aux snapshots, ce qui permet de gagner du temps.
