**ETAPE 1**

Lors du TP1, nous avons vu que Calculator était composée de cinq services. Comme nous sommes limités à un conteneur par VM, nous avons choisi de créer cinq VM.

Calc-service reçoit les requêtes des utilisateurs et fait appel aux autres services. Nous avons donc choisi le flavor insa-small pour celui-ci et insa-tiny pour les autres. Cela représente au total six vCPU et cinq Go de RAM, ce qui respecte les contraintes du TP.

Les services devant communiquer entre eux, toutes les VM seront dans le même réseau privé. Seule la VM de calc-service aura une IP flottante puisqu'elle est destinée aux utilisateurs. Le routeur routerdefault permettra de relier le réseau privé au réseau externe et les groupes de sécurité permettront de contrôler les communications.

<img width="942" height="652" alt="architecture_TP3 drawio" src="https://github.com/user-attachments/assets/a931c50b-8e3f-4f9a-b6bc-45435546c8b6" />
