# serveur-durci

Un portable de plus de 14 ans transformé en serveur Debian / YunoHost, construit
autour d'une hypothèse : **un jour, un mot de passe sera volé.** Projet personnel,
décembre 2026.

**[Lire l'étude de cas (PDF, 4 pages)](1-construire.pdf)**

![Quatre attaquants, chacun arrêté par un mur différent](images/quatre-murs.png)

| Volet | Contenu | État |
|---|---|---|
| **1. Construire** | Les choix, l'installation, la première panne | [Publié](1-construire.pdf) |
| **2. Attaquer** | Ports visibles, double authentification, audit | À venir |
| **3. Corriger** | Ce qui a cédé, les réparations, l'attaque rejouée | À venir |

## Contexte

Un groupe d'étudiants veut héberger ses fichiers et son agenda, sans budget ni équipe
de sécurité. La machine sera installée chez l'un d'eux : il faut donc aussi protéger
son réseau à lui.

## Ce qui est en place

| Domaine | Protection | Fichier |
|---|---|---|
| Identité | SSH : mot de passe et code temporaire, imposés aux administrateurs | [`pam-sshd.exemple`](config/pam-sshd.exemple), [`90-ssh_2fa`](config/90-ssh_2fa) |
| Architecture | Tunnel WireGuard, une clé par appareil, accès limité au serveur | [`wg0.conf.exemple`](config/wg0.conf.exemple), [`client.conf.exemple`](config/client.conf.exemple) |
| Architecture | IPv6 coupé, pour qu'il ne contourne pas le tunnel | [`90-ipv6-off.conf.exemple`](config/90-ipv6-off.conf.exemple) |
| Détection | Notification à chaque connexion SSH, avec le compte et l'origine | [`alerte-ssh`](scripts/alerte-ssh) |
| Détection | Contrôle quotidien du disque, de la place et des services | [`etat-machine`](scripts/etat-machine) |
| Entretien | Correctifs de sécurité Debian automatiques | `unattended-upgrades` |

## Pour comprendre

- [**choix.md**](docs/choix.md) : ce que j'ai retenu, ce que j'ai écarté, et pourquoi.
- [**pannes.md**](docs/pannes.md) : quatre pannes, et comment je les ai trouvées.
- [**cours.pdf**](docs/cours.pdf) : le cours illustré de 40 pages, commande par commande.

## Limites

- Le serveur n'a pas encore été attaqué. C'est l'objet du volet 2.
- Un code à six chiffres peut être hameçonné en direct. Seule une clé matérielle l'empêche.
- La page d'administration de YunoHost n'a pas de second facteur : elle doit rester
  derrière le tunnel, ports 80 et 443 fermés sur la box.
- Aucun service n'est installé, et aucun document n'y sera déposé avant une sauvegarde
  sur un autre support.

## Réutiliser

Les fichiers de `config/` sont des exemples : clés, adresses et nom de carte réseau sont
à remplacer. Avant de toucher à SSH ou à PAM, garder une session ouverte et une copie de
chaque fichier.

## Auteur

Mathéo Glessmer, élève ingénieur à l'ENSIIE. Serveur installé, configuré et dépanné à la
main.
