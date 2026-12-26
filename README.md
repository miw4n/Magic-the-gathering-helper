Try me @ : https://miw4n.github.io/Magic-the-gathering-helper/

# Compteur de tour Magic / Magic Turn & Priority Counter

Application web autonome (HTML/CSS/JS) pour suivre les tours, la priorité, les étapes et les points de vie à **Magic: The Gathering** (2 à 4 joueurs), hébergeable directement sur **GitHub Pages**.

- **Mode Local (Table)** : disposition table (dont vue triangulaire à 3 joueurs), thèmes mana (`W/U/B/R/G/C`), images personnalisées locales, raccourcis d'étapes, *Pas d'attaque*, *Annuler* et chrono optionnel.
- **Mode Online (PeerJS P2P)** : chaque joueur joue sur son téléphone avec un **Admin (J1 / hôte)** faisant office de source de vérité, **pause automatique** en cas de déconnexion, **reconnexion par siège** (`sessionStorage`), contrôle admin (pause/reprise, forçage, ajustement PV, libération de siège) et thèmes individuels **sans transfert d'images perso** (un thème aléatoire est attribué côté hôte pour les autres joueurs si un joueur choisit *Custom*).


## Utilisation rapide

- **Local** : choisis **Local (Table)**, le nombre de joueurs (2–4), le chrono, les thèmes/images, puis lance la partie.
- **Online** :
  - **J1 (Admin)** : sélectionne **Online (PeerJS)**, choisis ton thème, laisse le code vide (ou saisis-en un) et clique **Créer (Admin J1)**.
  - **J2–J4** : entre le code du salon et clique **Rejoindre**.
  - **Déconnexion** : la partie se met en pause automatiquement et le chrono s'arrête en attendant la reconnexion ; l'Admin peut aussi reprendre ou forcer le passage.

## Limites techniques

- Signalisation via le serveur public PeerJS par défaut (disponibilité/latence variables selon le réseau ou les NAT/pare-feu mobiles).
- Les images personnalisées restent uniquement en local (`localStorage` / mémoire) et ne sont jamais envoyées en P2P.

---

# English

Standalone single-file web app (HTML/CSS/JS) to track turns, priority, phases/steps, and life totals for **Magic: The Gathering** (2–4 players), ready for **GitHub Pages**.

- **Local (Table) mode**: tabletop layouts (including a 3-player triangle layout), mana themes (`W/U/B/R/G/C`), local custom backgrounds, stop preferences, *No combat*, *Undo*, and an optional per-step timer.
- **Online (PeerJS P2P) mode**: one phone per player with an authoritative **Host/Admin (P1)**, **automatic pause** on disconnect, **seat reconnection** (`sessionStorage`), admin controls (pause/resume, force pass, life adjustments, release seat), and per-player themes **without sending custom images** (host assigns a random public theme to other players when *Custom* is selected).


## Quick start

- **Local**: pick **Local (Table)**, player count (2–4), timer, themes/images, then start.
- **Online**:
  - **P1 (Admin)**: select **Online (PeerJS)**, pick your theme, leave the room code blank (or enter one), and click **Créer (Admin J1)**.
  - **P2–P4**: enter the room code and click **Rejoindre**.
  - **Disconnects**: the match pauses automatically and the timer stops while waiting for reconnect; the Admin can also resume or force priority pass.

## Notes & limitations

- Uses PeerJS's default public signaling server (mobile carriers, strict NATs, or firewalls can affect P2P connections).
- Custom images stay strictly local (`localStorage` / memory) and are never transmitted over WebRTC.
