# Pannes

## 1. Le câble est branché, mais le réseau est mort

- **Ce que je voyais :** la carte est active, le câble est détecté, mais aucune adresse.
  La machine s'en donne une en `169.254`.
- **Ce que ça voulait dire :** elle a demandé une adresse, personne n'a répondu.
- **La preuve :** `ip -s link` affichait 0 paquet reçu. Le même câble marchait sur un autre PC.
- **La solution :** couper complètement l'alimentation, pas seulement redémarrer. La carte
  gardait son état bloqué. Ensuite, la box a donné une adresse.

## 2. Le tunnel est monté, mais rien ne passe

- **Ce que je voyais :** 100 % de paquets perdus, aucun message d'erreur.
- **Ce que ça voulait dire :** WireGuard se tait devant une clé inconnue.
- **La preuve :** `wg show` sur le PC : 1,59 Kio envoyés, 0 reçu. En comparant les deux
  machines, la clé du serveur n'était pas celle que le PC attendait.
- **La cause :** `serveur.pub` ne correspondait plus à la clé utilisée par le tunnel.
- **La leçon :** demander sa clé au tunnel (`wg show wg0 public-key`), pas au fichier.

## 3. La bonne clé est refusée

- **Ce que je voyais :** `Line unrecognized: 'PublicKey=...'`.
- **La cause :** la ligne n'était pas sous `[Peer]`. Dans ce fichier, un réglage appartient
  au dernier titre rencontré.
- **La leçon :** l'erreur accusait la clé, le problème était sa place.

## 4. L'alerte marche à la main, pas en vrai

- **Ce que je voyais :** le script envoyait bien la notification quand je le lançais. Une
  vraie connexion SSH ne déclenchait rien.
- **La preuve :** `grep alerte-ssh /etc/pam.d/sshd` ne renvoyait rien.
- **La cause :** le script existait, mais personne ne l'appelait.
- **La leçon :** tester une pièce ne teste pas l'assemblage.
