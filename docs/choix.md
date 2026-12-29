# Choix

## Contre qui

| Attaquant | Ce qu'il possède | Ce qui l'arrête |
|---|---|---|
| Un robot qui balaie Internet | rien | la box, fermée sauf un port |
| Un hameçonneur | un mot de passe | le tunnel : il n'a pas la clé de l'appareil |
| Un voleur d'ordinateur | la clé du tunnel | le mot de passe SSH |
| Les deux à la fois | la clé et le mot de passe | le code du téléphone |

## Accès à distance : WireGuard

| Solution | Pour | Contre |
|---|---|---|
| **WireGuard** | Ne répond pas aux inconnus, configuration courte | Un port à ouvrir |
| SSH et web ouverts à tous | Rien à installer | Chaque faille devient urgente |
| Tailscale | Aucun port à ouvrir | Une entreprise gère l'annuaire des clés |
| Service Tor `.onion` | L'adresse de l'hôte reste cachée | Trop lent pour des fichiers |

Je l'ai installé avec le paquet Debian plutôt qu'avec l'application YunoHost, qui active
le relais entre réseaux. Ici, `net.ipv4.ip_forward` doit rester à `0` : les membres du VPN
atteignent le serveur, pas les appareils de l'hôte.

## Connexion SSH : mot de passe et code temporaire

Une clé SSH est solide si son propriétaire la protège, mais le serveur ne peut pas le
vérifier. J'ai préféré une règle qu'il applique lui-même. Un administrateur qui n'a pas
enregistré son téléphone est refusé.

YunoHost réécrit `sshd_config` à certaines mises à jour. La règle passe donc par un hook,
relancé à chaque réécriture.

## Alertes : ntfy

Un canal ntfy n'a pas de mot de passe : son nom, tiré au hasard, en tient lieu. Le message
ne contient que le compte, l'origine et l'heure. L'envoi se fait vers l'extérieur, pour
qu'un intrus ne puisse pas l'effacer.
