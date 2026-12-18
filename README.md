# Plateforme de conteneurs de pentesting à la demande

Projet 5 du cours « Outils de déploiement de plateformes » (INSA Centre Val de Loire, 4A STI, 2026-2027), encadré par Dr Nadia Fettah. Projet de groupe de 4 personnes.

Un utilisateur se connecte à une application web, loue un environnement pour une durée de 5 minutes à 8 heures et obtient un terminal dans son navigateur. Chaque environnement est un conteneur Docker durci, isolé de ceux des autres utilisateurs. Toute l'infrastructure est décrite en code (Vagrant, Ansible, Docker Compose).

## Architecture

Quatre machines virtuelles Debian 12 :

| Machine | Rôle |
|---|---|
| Controller (`192.168.56.10`) | Flask (gunicorn), PostgreSQL, Traefik, Watcher |
| Workers 1 à 3 (`192.168.56.11` à `.13`) | Docker, Worker Agent, conteneurs des utilisateurs |

- **Traefik** reçoit le trafic HTTP (port 80) et le transmet à Flask.
- **Flask et le Watcher** partagent la même base PostgreSQL (utilisateurs, locations, instances, Workers).
- **Le Controller pilote Docker sur les Workers** via le SDK Python et une connexion `ssh://`, avec une clé ed25519 générée par Ansible.
- **Le terminal web** est fourni par ttyd (port 7681 du conteneur), exposé sur un port choisi par Docker.

## Fonctionnalités

- **Infrastructure** : `vagrant up` crée les 4 machines puis lance Ansible (rôles `common`, `docker`, `docker_remote`, `pentest_image`, `worker`, puis `deploy.yml`). Rejouer le provisionnement ne modifie rien (`changed=0`).
- **Application web** : inscription, connexion (mots de passe hachés en PBKDF2-SHA256, sessions Flask-Login), dashboard des instances. Validation côté serveur : CPU de 0,5 à 4 cœurs, RAM de 256 à 8192 Mo, durée de 5 à 480 min, une seule instance active par utilisateur.
- **Conteneur durci** : utilisateur non root (uid 1000), toutes les capacités Linux retirées, `no-new-privileges`, système de fichiers en lecture seule (sauf `/home/pentest` et `/tmp` en tmpfs de 64 Mo), 256 processus maximum, CPU et mémoire limités, un réseau Docker par utilisateur. Image basée sur `debian:bookworm-slim` avec nmap, curl et netcat.
- **Worker Agent** : enregistrement au démarrage puis heartbeat toutes les 10 s.
- **Watcher** (cycle de 10 s) : un Worker sans heartbeat depuis 30 s passe en OFFLINE et ses instances sont recréées sur un autre Worker disponible ; un conteneur arrêté est relancé 3 fois au plus avant de passer en FAILED.

## Vérifications effectuées

- Durcissement contrôlé sur un conteneur loué depuis le dashboard : `whoami` renvoie `pentest`, écriture à la racine refusée, `nmap -sS` refusé, capacités à zéro, `NoNewPrivs` à 1.
- Traefik testé seul avec deux services : les routes suivent l'état de Docker sans redémarrage.
- Reprise après panne testée **en local** avec deux Workers déclarés sur le même Docker. Ce test n'a pas encore été rejoué avec de vraies machines virtuelles.

## Limites connues et pistes

- Le terminal ttyd n'est pas authentifié : toute personne qui connaît l'adresse et le port obtient un shell.
- Les routes `/workers/register` et `/workers/heartbeat` ne demandent aucune authentification.
- L'expiration des locations n'arrête pas encore le conteneur.
- Le Worker Agent n'est pas encore déployé par Ansible.
- Le premier Worker disponible est choisi, sans tenir compte des ressources libres.
- Le catalogue propose Kali et Parrot, mais l'image `pentest-image` est toujours utilisée.
- Pistes DevSecOps : tests et intégration continue, analyse des images (Trivy), détection de secrets, HTTPS sur Traefik, `known_hosts` géré par Ansible.

## Technologies

Vagrant · Ansible · Docker · Docker Compose · Traefik · Flask · PostgreSQL · ttyd · Python

## Ma contribution

- Le `Vagrantfile` et les playbooks Ansible : création des 4 machines, configuration, construction de l'image sur chaque Worker et déploiement de la stack sur le Controller.
- La liaison entre le front-end et le back-end : une seule action, la location depuis le dashboard, déclenche toute la chaîne (choix d'un Worker, création du conteneur, enregistrement de l'instance en base, bouton d'accès au terminal).

## Équipe

Abdi Ould Jiyid Isselmou, Abdoul Nassirou Garba Ibrahim, Awa Bathily, Fatoumata Binta Diallo
