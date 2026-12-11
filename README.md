# Projet Securite Reseau Perimetrique avec pfSense

Ce depot contient la documentation technique complete, les codes sources LaTeX et les supports de presentation relatifs au deploiement et a la mise en place d un pare-feu perimetrique sous pfSense CE 2.7.2.

Le laboratoire a ete realise au sein de l Ecole Superieure de Technologie de Safi (Universite Cadi Ayyad) dans le cadre de la filiere Bachelor en Technologie, option Ingenierie des Systemes d Information et Reseaux (ISIR).

---

## 1. Objectifs du Projet

- Deploiement de la passerelle pfSense sous FreeBSD avec segmentation stricte des flux WAN et LAN.
- Configuration du filtrage avec suivi des etats (Stateful Packet Inspection - SPI) et gestion dynamique de la table des etats (State Table).
- Audit et tracabilite des paquets rejetes au niveau des journaux systeme (System Logs).
- Blocage applicatif cible des reseaux sociaux et messageries (TikTok et WhatsApp) via le mecanisme d empoisonnement DNS controle (DNS Sinkholing / Host Overrides) sans rupture du trafic web general.

---

## 2. Architecture du Banc d Essai

- Hyperviseur : Oracle VM VirtualBox sur hote Intel Core i7 13e generation (16 Go RAM).
- Machine Passerelle : pfSense CE 2.7.2 (FreeBSD 64-bit, 3 Go RAM, 2 vCPU).
  - Interface WAN (em0) : 10.0.2.15/24 (Mode NAT VirtualBox).
  - Interface LAN (em1) : 192.168.1.1/24 (Mode Reseau interne LAN_pfSense).
- Machine Cliente : Linux Mint 22 XFCE (2 Go RAM, 2 vCPU).
  - Interface LAN : 192.168.1.100 (DHCP delivre par pfSense).

---

## 3. Structure du Depot

Le projet est organise de la maniere suivante :

- rapport/ : Contient le code source LaTeX (rapport_pfsense.tex) et le rapport technique final (rapport_pfsense.pdf).
- presentation/ : Contient le support de soutenance LaTeX Beamer (presentation_pfsense.tex) et sa version compilee (presentation_pfsense.pdf).
- images/ : Dossier regroupant les 17 captures d ecran numerotees prouvant chaque etape de deploiement, de filtrage ICMP et de blocage DNS de TikTok et WhatsApp, ainsi que le logo de l etablissement.

---

## 4. Instructions pour la Compilation des Fichiers LaTeX

Pour modifier ou recompiler ce travail avec d autres parametres :

1. Cloner le depot localement :
   git clone https://github.com/VOTRE_COMPTE/Projet-Securite-Reseau-pfSense.git
   cd Projet-Securite-Reseau-pfSense

2. Compilation du rapport :
   pdflatex rapport/rapport_pfsense.tex

3. Compilation de la presentation Beamer :
   pdflatex presentation/presentation_pfsense.tex

Il est egalement possible d importer directement l ensemble des dossiers dans un editeur en ligne comme Overleaf.

---

## 5. Identification Academique

- Realise par : Saleh Mamahat Saleh
- Formation : Bachelor en Technologie
- Option : Ingenierie des Systemes d Information et Reseaux (ISIR)
- Etablissement : Ecole Superieure de Technologie de Safi - Universite Cadi Ayyad
- Annee Universitaire : 2025 - 2026

### Liens de telechargement des images ISO :
- pfSense CE 2.7.2 : https://atxfiles.netgate.com/mirror/downloads/
- Linux Mint 22 XFCE : https://linuxmint.com/download.php