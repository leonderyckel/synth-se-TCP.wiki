Léon de Ryckel, 2TL2, 31/12/2023

# Synthèse sur les notions avancées de TCP

## A) Les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission

Le protocole tcp opère sur la couche de transport et y assure une fiabilité dans les transmissions et nous allons voir dans cette première partie de la synthèse les différents mécanismes mis en oeuvre par tcp pour garantir cette fiabilité:
<img width="1139" alt="Capture d’écran 2023-12-31 à 15 56 17" src="https://github.com/leonderyckel/synth-se-TCP/assets/147375760/9e219e70-5569-49ff-b233-fac51b5ed8ad">
<br> Voici la structure d'un segment tcp. Nous allons donc nous baser la dessus pour voir tous les mécanismes qui y sont mis en oeuvre.

### Numérotation des séquences, SYN, ACK et FIN

- Dans le cadre d'une transmission de données tcp, la connexion va s'établir via le three way handshake, cela va établir une connexion fiable entre les deux hôtes. L'émetteur va envoyer un segment tcp avec un flag syn qui signifie qu'il veut initier la connexion.Ce premier paquet contient un numéro de séquence initial choisi par l'hôte initiateur pas forcément 1 ou 0. Le récepteur va répondre avec un ACK que je vais expliquer un peu plus tard mais qui est en quelque sorte un accusé de réception ainsi qu'avec un flag syn qui indique qu'il accepte aussi d'établir la connexion car des données s'échange dans les deux sens en tcp. Ensuite la 3 ème étape pour initialiser la connexion est le récepteur qui envoie à son tour un segment ACK pour confirmer la réception du segment SYN-ACK du récepteur.

- Chaque séquence est numéroté avec le numéro du premier octet de cette séquence et donc chaque octet est numéroté séquentiellement, cela permet que dans le cas ou les segments n'arriveraient pas dans le bon ordre que le récepteur puisse les réorganiser et aussi voir si il y a des données manquantes. Lorsqu'un paquet est créé, un numéro de séquence est attribué à son premier octet et cela implique une numérotation séquentielle de tous les octets suivants dans ce paquet. Ce numéro est inclus dans l'en-tête du paquet et lorsqu'un segment arrive au destinataire, le numéro de séquence du premier octet est utilisé pour s'assurer que le segment s'insère correctement dans l'ordre global des données.Les accusés de réception envoyés par le destinataire contiennent le numéro de séquence du prochain octet attendu. Voici un exemple concret. Si un segment avec un numéro de séquence de départ est de 100 et que ce segment contient 10 octets, l'ACK retourné par le récepteur indiquera le numéro de séquence 110, car c'est le prochain octet attendu. 

- L'ACK est en quelque sorte un accusé de réception qui indique que le segment d'octets précédant a bien été reçu et indique le numéro de séquence du prochain octet attendu. **Si l'expéditeur ne reçoit pas d'ACK pour un certain numéro de séquence dans un certains délai, il suppose que les octets ont été perdus et les retransmet**. Avec la numérotation cela permet que même si des données sont perdues ou arrivent dans le désordre, elles peuvent être retransmises et correctement reçues.

- Voici un schéma qui détaille bien cela
<img width="1199" alt="Capture d’écran 2023-12-31 à 16 16 29" src="https://github.com/leonderyckel/synth-se-TCP/assets/147375760/fd8e347c-6898-4f0a-bde4-5af46215cc3b">

- On va maintenant analyser cela avec un exemple concret, dans cette trace wireshark d'une requête d'une page http qui se déroule avec le protocole tcp. On peut voir que le client envoie un paquet avec le flag SYN activé pour commencer la connexion. Le Seq = 0 ce qui veut donc dire que ce premier segment tcp commence avec l'octet numéro 0. Le serveur est 192.168.0.4 et le client 192.168.0.19

<img width="1370" alt="Capture d’écran 2023-12-31 à 14 14 36" src="https://github.com/leonderyckel/synth-se-TCP/assets/147375760/4a7b6250-372c-49a1-b005-df9cb27d4eee">




1) Etablissement de la connexion

- Le serveur répond avec un paquet avec les flags SYN et ACK. Le Seq = 0 ce qui veut donc dire que ce premier segment tcp commence avec l'octet numéro 0. Le Ack est présent et égale à la valeur du prochain segment qu'il attends donc le 1.

- Le client répond avec un ACK pour le SYN du serveur celui à la valeur 1.

2) Pendant la transmission

! Delayed Acknowledgement: Les destinataires TCP n'acquittent pas toujours chaque paquet individuellement. Dans le cas-ci plusieurs paquets sont envoyés avec des numéros de séquence qui augmentent, mais le numéro Ack ne change pas ce qui est le cas ici car l'émetteur peut envoyer plusieurs paquets avant d'attendre de recevoir un ack pour ceux-ci (ce point est detaillé plus tard avec la receive window etc) 

- On voit du coté serveur que les numéros de séquence augmente à chaque flux de données ce qui est normal mais on voit que l'ack donc le numéro du premier octet qu'il attend lors du prochain flux coté client ne bouge pas et cela est au delayed Acknowledgement expliqué ci-dessus.

- Coté client celui-ci renvoie tous les ACK qui augmente pour confirmer l'arrivé de tous les flux coté serveur. Néanmoins lui n'envoie plus de données à ce moment là et donc son seq reste le meme.

3) Fin de la transmission

- On peut voir que le serveur envoie un segment avec le flag FIN activé, ce qui signifie qu'il n'a plus de données à envoyer. Le numéro de séquence (Seq) de ce segment suit le dernier octet de données envoyé dans le flux et donc l'ACK du dernier paquet coté client. Le client répond avec un segment ACK. Ce segment ACK ne termine pas la connexion, il reconnaît simplement la réception du FIN du client. L'ACK est le numéro de séquence du FIN du serveur plus un. Après avoir envoyé l'ACK et une fois que le client est également prêt à clôturer la connexion, il envoie son propre segment FIN, avec son propre numéro de séquence. Pour finir, le serveur envoie un ACK pour reconnaître le FIN du client. Cet ACK finalise la clôture de la connexion du côté du client.


### Checksum

- Le checksum est une partie cruciale de l'en-tête TCP qui est utilisée pour vérifier l'intégrité des données dans chaque segment TCP et si ces données n'ont pas été endommagées ou modifiées lors du transfert. Le checksum est calculé en prenant la valeur binaire de tous l'header TCP avec les données ainsi que le pseudo-header comme ce qui est indiqué dans le shcéma ci-dessous.
 
- Déroulement:
Avant qu'un segment TCP ne soit envoyé, l'émetteur calcule une sorte de résumé des données qu'il contient. Ce résumé est appelé checksum et il l'ajoute au segment TCP qu'il envoie. Lorsque le segment arrive à sa destination, le récepteur calcule à nouveau le checksum pour les données reçues. Celui-ci  est comparé au checksum qui a été envoyé avec les données si les 2 checksums sont égaux tout est bon. Néanmoins, 
si elles ne correspondent pas, cela indique qu'une erreur s'est produite pendant la transmission. Le segment est alors généralement rejeté, et l'émetteur est informé de renvoyer les données.

![tcppseudocalc](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/7bbe91f8-a62d-4614-a678-d1e30d3a6672)

### Retransmission des données perdues et SACK

- Le mécanisme de retransmission de données garantit que toutes les données envoyées par l'émetteur arrivent au destinataire. Il utilise les flags ACK et le Timeouts de retransmission pour pouvoir y parvenir.

- La retransmission se produit lorsque des paquets de données sont perdus, ce qui conduit à un aucun ACK pour confirmer l'arrivée des données. Ce manque d'accusé de réception déclenche un timer, qui mène à la retransmission des paquets de données lorsque ce timer est écoulé. Cela peut aussi arriver si l'émetteur reçoit trois ACK dupliqués pour le même paquet (ce qui signifie que le destinataire a reçu des paquets suivant celui qui est supposé perdu), l'émetteur considère cela comme un signe que le paquet a été perdu cela s'appelle le fast retransmit que je vais plus developper dans la deuxieme partie de la synthèse.

- Tcp peut aussi utiliser l'option SACK pour optimiser le renvoie des paquets perdus. Quand des paquets sont perdus pendant une série de transmissions, SACK permet au récepteur d'indiquer à l'expéditeur exactement quels paquets spécifiques ont été reçu. Cette méthode améliore l'efficacité de la retransmission en réduisant le nombre de paquets qui doivent être renvoyés, surtout dans des situations où les pertes de paquets sont dispersées ou non consécutives. Cela évite de renvoyer une séquence entière de paquets lorsque seuls quelques-uns ont été perdu. SACK aide à gérer la congestion en permettant une récupération plus rapide et plus précise après la perte de paquets --> je parle de cette congestion et récupération dans la deuxième partie de la synthèse.
![Sack](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/a152a922-325e-4586-9a30-3d766c6d39c3)
- Pour bien comprendre le fonctionnement du SACK voici un shcéma. Le récepteur confirme la réception du premier paquet avec "ACK-1", indiquant qu'il a reçu le paquet numéro 0 et s'attend à recevoir le paquet numéro 1 ensuite. Cependant, le paquet 1 est perdu, et le récepteur reçoit ensuite le paquet numéro 2. Le récepteur envoie "ACK-1, SACK 2-3" pour indiquer qu'il a reçu le paquet numéro 2 (et attend toujours le paquet 1). Le "SACK 2-3" ne signifie pas que le paquet 3 a été reçu, il signifie que le paquet numéro 2 a été reçu. La notation "2-3" indique que le récepteur a reçu tous les paquets jusqu'au numéro 3, exclus. Le paquet numéro 3 n'est pas inclus dans ce qu'il a reçu. En utilisant les informations SACK, l'émetteur sait quels paquets ont été reçus et lesquels doivent être retransmis.Même si d'autres paquets arrivent (comme les numéros 4, 5 et 6), le récepteur continue de signaler qu'il attend le paquet numéro 1. Une fois que l'émetteur reçoit cette information, il sait qu'il doit retransmettre uniquement les paquets manquants au lieu de tous les paquets après le premier manquant, rendant ainsi le processus de retransmission plus efficace.


### Contrôle de flux

Le controle de flux vise à éviter la surcharge du récepteur en adaptant le débit de l'émetteur à la capacité actuelle du récepteur. Différentes méthodes sont employé en tcp pour contrôler le flux et éviter une surcharge des données.

- Le récepteur va lui transmettre sa **receive window** ce qui va déterminer la **send window** de l'émetteur donc le nombre de paquets (ou plus précisément, le nombre d'octets) que l'émetteur peut envoyer avant de devoir attendre un  ACK du récepteur.  La taille de la fenêtre de réception peut changer au cours de la connexion, en fonction de l'espace disponible dans le tampon du récepteur. L'émetteur ne doit pas envoyer plus de données que la taille de la fenêtre de réception du récepteur à tout moment. Si la receive window est pleine (c'est-à-dire, l'émetteur a envoyé des données remplissant la fenêtre, mais n'a pas encore reçu d'ACK), l'émetteur doit arrêter d'envoyer des données et attendre que la fenêtre se libère. Pour optimiser la transmission, le récepteur peut envoyer des ACKs pour des segments spécifiques, permettant à l'émetteur de comprendre quelles parties du flux ont été reçues avec succès et quelles parties peuvent nécessiter une retransmission. TCP utilise une technique appelée sliding window qui permet à receive window de se déplacer au fur et à mesure que les données ont été confirmé par un ACK. Cela signifie que pour chaque segment de données reçu et ou un ACk a été envoyé à l'émetteur , la fenêtre se "déplace" pour accepter de nouveaux segments.

![1_KvfIrP_Iwq40uVdRZYGnQg](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/4ebdc29b-1ee2-4566-855c-f76ece24bd48)

On peut voir dans ce schéma que L'émetteur ne peut pas envoyer de données au-delà de la "fenêtre utilisable" pour s'assurer que le récepteur peut gérer le flux de données. À mesure que les données sont acquittées, la fenêtre d'envoi "glisse" vers l'avant, permettant l'envoi de segments supplémentaires. Cela assure que l'émetteur adapte son envoi en fonction de la capacité de traitement du récepteur.

### Controle de congestion
Voir : deuxième partie de la synthèse mais le controle de congestion est aussi un mécanisme qui permet à tcp de fournir cette fiablité.

### Sécurité

Bien que TCP seul ne sécurise pas les données, les protocoles de sécurité comme TLS/SSL, SSH, et les services VPN, ainsi que des outils de réseau comme les pare-feu et les systèmes IDS/IPS, travaillent au-dessus de TCP pour fournir une transmission de données sécurisée. Ils garantissent que les données sensibles restent confidentielles pendant leur transport à travers des réseaux potentiellement non sécurisés.

## B) Les mécanismes de contrôle de congestion dans TCP

La congestion réseau est donc une réduction de la performance d'un réseau, caractérisée par une diminution de la vitesse de transmission des paquets et des difficultés à les amener à leur destination. Cette dégradation peut se manifester par la perte de paquets ou par un ralentissement de la transmission en raison d'un trafic trop grand ce qui est étroitement lié au mécanismes de retransmission de données expliqué dans la partie 1 ci-dessus. Ces problèmes peuvent à cause d'une bande passante insuffisante pour le nombre d'utilisateurs, ou par des routeurs incapables de gérer efficacement le volume de paquets à acheminer.Pour pallier ces problèmes, plusieurs protocoles ont été développés avec des stratégies visant à minimiser la congestion et à maintenir une communication fluide sur le réseau. Parmi ces protocoles, nous examinerons le TCP (Transmission Control Protocol) et ses méthodes spécifiques pour prévenir et gérer la congestion réseau. On va les détailler chronologiquement et point par point.

### 1) Slow Start

Après le Three-way handshake qui initialise la connexion. Ils vont se mettre d'accord sur la quantité de données qui peuvent être envoyées avant de devoir attendre un accusé de réception (ACK) du destinataire. Ils vont aussi se communiquer la taille maximale d'un segment/paquet (MSS) et en fonction de cette taille, la fenêtre de congestion initiale appellé --> cwnd est égale à 4 si un MSS contient moins ou égale à 1095 octets; 3 si un MSS contient entre 1095 et 2190 octets et 4 si un MSS contient plus de 2190 octets. Une fois que tout cela a été défini, l'algorithme slow start démarre. Après l'envoi des premiers segments, le récepteur acquitte leur réception par un ou plusieurs ACK. Si ces ACK sont correct, l'algorithme slow start va doubler le nombre de données envoyé pour l'envoi suivant. C'est à dire qu'il y aura plus de paquet de taille MMS envoyé d'un coup. Ce processus se poursuit jusqu'à ce que le client indique, par un ACK, qu'il n'a pas pu recevoir ou traiter tous les paquets à temps, signalant ainsi une congestion. À ce moment, la valeur de cwnd est réduite de moitié et TCP passe en mode d'évitement de la congestion (Congestion Avoidance). Une autre raison de passer en mode Congestion Avoidance est le dépassement du seuil ssthresh, défini durant le "three-way handshake", qui limite la quantité de données que le démarrage lent peut envoyer avant de passer à l'évitement de la congestion.

![Imagereedit](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/ab141b5a-5293-4149-bf42-d0856ddaa9e6)

- Exemple concret avec une trace wireshark tiré d'une vidéo youtube.
![Capture d’écran 2023-12-31 à 20 59 52](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/6775c846-b9aa-431f-8c76-77a16ba83af3)
- On peut voir dans cet exemple d'abord dans le three way handshake que les 2 appareils se sont mis d'accord sur la taille d'un paquet MMS. On peut voir ensuite que la première partie en bleu qui est la première "fenêtre" que 9 paquets sont envoyé et on voit que la collone bytes in flight augmente proportionnellement car elle correspond aux nombres de bits qui n'ont "pas encore été approuvé" par le récepteur car on a pas encore reçu d'ack pour ceux-ci. Quand l'ack est reçu et vient donc approuver que les bits qui n'avaient pas encore été approuvé ont bien été recu, on voit que la fenêtre augmente il y a plus de paquets envoyé comme on peut le voir dans l'image ci-dessous.
![Capture d’écran 2023-12-31 à 22 02 03](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/a7da71f9-1581-43c8-9015-3ff24a98770b)

### 2) Congestion Avoidance

- Après le slow start, la congestion avoidance devient actif donc une fois que la fenêtre de congestion (cwnd) a atteint le seuil de congestion (ssthresh) ou suite à une perte de paquet détectée par le récepteur. Contrairement au slow start qui augmente le cwnd de manière exponentielle, la congestion avoidance augmente cwnd de manière linéaire. Cela signifie que pour chaque RTT (Round-Trip Time) complet sans perte de paquet, cwnd est augmenté de 1 MSS (Maximum Segment Size), ce qui permet une croissance plus contrôlée et réduit le risque de congestion.
<br> ![téléchargement](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/151d4486-0a64-4158-8c42-1164ab36ac3e)

### 3) Congestion detection phase

- En cas de perte de paquet pendant la congestion avoidance (détectée par un timeout ou par la réception de trois accusés de réception dupliqués), TCP réagit en réduisant de moitié la valeur actuelle de ssthresh et en ajustant cwnd. Si la perte est détectée par un timeout, cwnd est réinitialisé à 1 MSS, ce qui signifie que TCP recommence avec une phase slow start. Si la perte est détectée par des accusés de réception dupliqués, TCP entre généralement dans une phase de Fast Recovery (expliqué ci-dessus) où cwnd est réduit à ssthresh mais pas à 1 MSS, permettant ainsi une reprise plus rapide.

### 4) Fast Retransmit et Fast recovery

Ces deux mécanismes interviennent après la détection d'une perte de paquet. Ils permettent une récupération plus rapide de la congestion et minimisent les délais de transmission.

- Le Fast Retransmit est déclenché lorsqu'un expéditeur reçoit trois ack dupliqués pour le même paquet. Cela indique généralement qu'un paquet suivant celui acquitté a été reçu, mais pas le paquet lui-même, suggérant ainsi une perte de paquet. Au lieu d'attendre l'expiration du timeur pour retransmettre le paquet perdu, l'expéditeur retransmet immédiatement le paquet pour lequel il a reçu les ack dupliqués. 

![fVsBQ](https://github.com/leonderyckel/synth-se-TCP/assets/147375760/3d1c487e-46c7-4cfd-b4a0-43138add32c1)
- En voici l'exemple schématique. L'hôte B envoie plusieurs ACKs avec la même valeur (ack=100), qui est le numéro de séquence du segment qu'il s'attend à recevoir après le dernier segment reçu avec succès. Cela indique que l'hôte B a reçu des segments qui suivent celui qui est perdu. Avant même l'expiration du temporisateur associé au segment perdu, l'hôte A retransmet le segment manquant (seq=100 avec 20 octets de données), car il a détecté la perte de paquet à travers les accusés de réception dupliqués.

- Le fast recovery qui intervient après le fast retransmission. Une fois le paquet manquant retransmis, TCP n'attend pas que la fenêtre de congestion se reconstruise à partir de 1 MSS (comme dans Slow Start). cwnd est généralement réduit à ssthresh plus un montant pour chaque segment qui a été confirmé par les ACKs dupliqués.  Lorsqu'un ACK est reçu pour le nouveau segment de données, cela indique que la retransmission a été réussie et que le réseau n'est plus congestionné. Une fois que l'ACK pour le paquet retransmis est reçu et que Fast Recovery est terminé, TCP passe en mode Congestion Avoidance.

### Sécurité et Contrôle de Congestion 

L'interaction entre la sécurité des données et le contrôle de congestion est un aspect souvent sous estimé mais importante dans la performance des réseaux TCP. La sécurité des données dans les transmissions TCP est généralement assurée par des protocoles de chiffrement comme TLS ou d'autres comme expliqué ci-dessus. Mais Le chiffrement augmente la taille des paquets pour plusieurs raisons. Par exemple Les protocoles de chiffrement ajoutent des en-têtes et des pieds de page aux paquets pour transporter les informations nécessaires.Pour gérer l'impact de la sécurité sur la congestion, TCP et les protocoles de sécurité utilisent différentes stratégies : Les protocoles de sécurité ajustent la taille des données envoyées pour éviter les problèmes de transmission. Les algorithmes modernes aident à gérer le trafic sur le réseau, adaptant l'envoi de données pour éviter les embouteillages. De plus, ils s'assurent que les données importantes sont renvoyées en priorité en cas de problème --> SACK (selective ack qui permet donc d'assurer la retransmission des données prioritaires). En résumé, la sécurité des données est cruciale, mais elle doit être gérée pour ne pas ralentir les échanges.


## Bibliographie et liens utilisés

- IEFT: [https://www.ietf.org/rfc/rfc793.txt](https://www.ietf.org/rfc/rfc793.txt)

- Jim Kurose: 3.5-1 TCP Reliability, Flow Control, and Connection Management [https://www.youtube.com/watch?v=UYJP-6mhF6E(https://www.youtube.com/watch?v=UYJP-6mhF6E)
- Jim Kurose:[https://www.youtube.com/watch?v=cIHiSR4j3g4](https://www.youtube.com/watch?v=cIHiSR4j3g4)

- Wikipedia:(https://en.wikipedia.org/wiki/Transmission_Control_Protocol)

- TCP Congestion Control: [https://www.youtube.com/watch?v=luF5MWuw1DY](https://www.youtube.com/watch?v=luF5MWuw1DY)

- Checksum: [https://www.tutorialspoint.com/calculation-of-tcp-checksum](https://www.tutorialspoint.com/calculation-of-tcp-checksum), [http://www.tcpipguide.com/free/t_TCPChecksumCalculationandtheTCPPseudoHeader-2.htm](http://www.tcpipguide.com/free/t_TCPChecksumCalculationandtheTCPPseudoHeader-2.htm)

- Retransmission: [https://www.javatpoint.com/tcp-retransmission](https://www.javatpoint.com/tcp-retransmission), [https://www.youtube.com/watch?app=desktop&v=Vvv7s9wWqqc](https://www.youtube.com/watch?app=desktop&v=Vvv7s9wWqqc)
