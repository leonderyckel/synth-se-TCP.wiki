Léon de Ryckel, 2TL2, 31/12/2023

# Synthèse sur les notions avancées de TCP

## Les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission

Comme nous le savons probablement déjà, le protocole tcp opère sur la couche de transport et y assure une fiabilité dans la transmission et nous allons voir dans cette première partie de la synthèse les différents mécanismes mis en oeuvre par tcp pour garantir cette fiabilité:

### Numérotation des séquences, SYN et ACK

-Dans le cadre d'une transmission de données tcp, la connexion va s'établir via le three way handshake, cela va établir une connexion fiable entre les deux hôtes. L'émetteur va envoyer un segment tcp avec un flag syn qui signifie qu'il veut initier la connexion.Ce premier paquet contient un numéro de séquence initial choisi par l'hôte initiateur pas forcément 1 ou 0. Le récepteur va répondre avec un ACK que je vais expliquer un peu plus tard mais qui est en quelque sorte un accusé de réception ainsi qu'avec un flag syn qui indique qu'il accepte aussi d'établir la connexion car des données s'échange dans les deux sens en tcp. Ensuite la 3 ème étape pour initialiser la connexion est le récepteur qui envoie à son tour un segment ACK pour confirmer la réception du segment SYN-ACK du récepteur.

-Chaque octet est numéroté séquentiellement, cela permet que dans le cas ou les segments n'arriveraient pas dans le bon ordre, le récepteur peut les réorganiser et aussi de voir si il y a des données manquantes. Lorsqu'un paquet est créé, un numéro de séquence est attribué à son premier octet et cela implique une numérotation séquentielle de tous les octets suivants dans ce paquet. Ce numéro est inclus dans l'en-tête du paquet et lorsqu'un segment arrive au destinataire, le numéro de séquence du premier octet est utilisé pour s'assurer que le segment s'insère correctement dans l'ordre global des données.Les accusés de réception envoyés par le destinataire contiennent le numéro de séquence du prochain octet attendu. Voici un exemple concret Cela si un segment avec un numéro de séquence de départ est de 100 et que ce segment contient 10 octets, l'ACK retourné par le récepteur indiquera le numéro de séquence 110, car c'est le prochain octet attendu. 

-L'ACK est en quelque sorte un accusé de récéption qui indique que le segment d'octets précédant a bien été reçu et indique le numéro de séquence du prochain octet attendu. Si l'expéditeur ne reçoit pas d'ACK pour un certain numéro de séquence dans un certains délai, il suppose que les octets ont été perdus et les retransmet. Avec la numérotation cela permetque même si des données sont perdues ou arrivent dans le désordre, elles peuvent être retransmises et correctement reçues.

<img width="1370" alt="Capture d’écran 2023-12-31 à 14 14 36" src="https://github.com/leonderyckel/synth-se-TCP/assets/147375760/4a7b6250-372c-49a1-b005-df9cb27d4eee">



## Bibliographie et liens utilisés

Jim Kurose: 3.5-1 TCP Reliability, Flow Control, and Connection Management [https://www.youtube.com/watch?v=UYJP-6mhF6E](https://www.youtube.com/watch?v=UYJP-6mhF6E)
