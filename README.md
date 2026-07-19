# 🚀 Ansible Infrastructure Automation

> Déploiement automatisé d'un serveur web Nginx avec Ansible (playbooks et rôles) sur une infrastructure conteneurisée Docker — Projet DevOps sur Kali Linux

![Ansible](https://img.shields.io/badge/Ansible-2.20.3-red?logo=ansible)
![Docker](https://img.shields.io/badge/Docker-28.5.2-blue?logo=docker)
![Nginx](https://img.shields.io/badge/Nginx-1.18.0-green?logo=nginx)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-2026-purple?logo=kalilinux)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📋 Table des matières

- [Présentation du projet](#-présentation-du-projet)
- [Architecture](#-architecture)
- [Prérequis](#-prérequis)
- [Structure du projet](#-structure-du-projet)
- [Étape 1 — Installation d'Ansible](#étape-1--installation-dansible)
- [Étape 2 — Inventaire et nœud cible](#étape-2--inventaire-et-nœud-cible)
- [Étape 3 — Playbooks](#étape-3--playbooks)
- [Étape 4 — Rôles Ansible](#étape-4--rôles-ansible)
- [Problèmes rencontrés et solutions](#-problèmes-rencontrés-et-solutions)
- [Résultats obtenus](#-résultats-obtenus)
- [Commandes de vérification](#-commandes-de-vérification)
- [Pistes d'amélioration](#-pistes-damélioration)

---

## 📖 Présentation du projet

Ce projet illustre les fondamentaux de l'**automatisation d'infrastructure** (Infrastructure as Code) en utilisant **Ansible**, l'un des outils DevOps les plus répandus en entreprise.

### Pourquoi l'automatisation d'infrastructure ?

| Avantage | Description |
|---|---|
| **Reproductibilité** | Un playbook garantit la même configuration sur 1 ou 1000 serveurs |
| **Gain de temps** | Ce qui prend des heures manuellement se fait en quelques minutes |
| **Documentation vivante** | Le playbook est à la fois script et documentation à jour |
| **Scalabilité** | La même automatisation s'applique à n'importe quelle échelle |
| **Traçabilité** | Les fichiers YAML versionnés avec Git tracent chaque modification |

### Les 4 étapes du projet

```
1. Contrôle  →  Installer Ansible sur la machine de contrôle
2. Inventaire →  Définir les nœuds cibles dans un fichier d'inventaire
3. Playbooks  →  Automatiser l'installation de Nginx
4. Rôles      →  Organiser le code en rôles réutilisables
```

---

## 🏗️ Architecture

```
Machine hôte Windows
└── VirtualBox
    └── VM Kali Linux (Machine de contrôle)
        ├── Ansible 2.20.3 installé
        ├── Docker 28.5.2 installé
        └── Conteneur Docker : node1 (Nœud cible)
            ├── Ubuntu 22.04
            ├── SSH (port 2222 → 22)
            ├── Python 3.10
            └── Nginx 1.18.0 (déployé par Ansible)
```

**Principe de fonctionnement :**

```
[Kali Linux]  ──SSH──►  [node1 / Ubuntu 22.04]
   Ansible                   Nginx déployé
   (contrôle)                (nœud cible)
```

> **Pourquoi Docker plutôt qu'une seconde VM ?**
> Docker offre un environnement léger et rapide à mettre en place. Du point de vue d'Ansible, un conteneur accessible en SSH avec Python installé se comporte exactement comme un vrai serveur Linux distant.

---

## ✅ Prérequis

- Machine virtuelle **Kali Linux** (VirtualBox)
- Connexion Internet active depuis la VM
- Compte **GitHub** (pour le versionning)
- **Ansible** ≥ 2.14
- **Docker** ≥ 24.0
- **sshpass** (authentification SSH par mot de passe)

---

## 📁 Structure du projet

```
ansible-projet/
├── ansible.cfg                  # Configuration générale
├── inventaire/
│   ├── hosts.ini                # Déclaration des nœuds cibles
│   └── group_vars/              # Variables par groupe
├── playbooks/
│   ├── test.yml                 # Playbook de validation initiale
│   ├── install_nginx.yml        # Playbook direct (sans rôle)
│   └── site.yml                 # Playbook principal (via rôle)
├── roles/
│   └── nginx/
│       ├── tasks/main.yml       # Tâches d'installation
│       ├── handlers/main.yml    # Redémarrage conditionnel
│       ├── files/index.html     # Page d'accueil personnalisée
│       ├── defaults/main.yml    # Variables par défaut
│       ├── meta/main.yml        # Métadonnées du rôle
│       ├── templates/           # Templates Jinja2
│       └── vars/main.yml        # Variables internes
└── templates/                   # Templates globaux
```

---

## Étape 1 — Installation d'Ansible

### Objectif

Installer Ansible sur la **machine de contrôle** (VM Kali Linux). Ansible ne s'installe que sur cette machine — les nœuds cibles n'ont besoin que de SSH et Python.

### Commandes

```bash
# Mettre à jour les dépôts
sudo apt update && sudo apt upgrade -y

# Installer Ansible
sudo apt install -y ansible

# Vérifier l'installation
ansible --version
```

### Résultat attendu

```
ansible [core 2.20.3]
  config file = None
  python version = 3.13.14
  executable location = /usr/bin/ansible
```

---

## Étape 2 — Inventaire et nœud cible

### Objectif

Définir les machines à administrer et créer un nœud cible Docker accessible en SSH.

### Création du nœud cible (conteneur Docker)

```bash
# Installer Docker
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker

# Créer le conteneur node1
sudo docker run -d --name node1 -p 2222:22 ubuntu:22.04 sleep infinity

# Installer SSH et Python dans le conteneur
sudo docker exec -it node1 bash -c "apt update && apt install -y openssh-server sudo python3"

# Créer l'utilisateur ansible
sudo docker exec -it node1 bash -c "useradd -m -s /bin/bash ansible && echo 'ansible:ansible123' | chpasswd && usermod -aG sudo ansible"

# Démarrer SSH
sudo docker exec -it node1 bash -c "mkdir -p /var/run/sshd && service ssh start"

# Tester la connexion
ssh ansible@localhost -p 2222
```

### Fichier d'inventaire (`inventaire/hosts.ini`)

```ini
[local]
localhost ansible_connection=local

[webservers]
node1 ansible_host=127.0.0.1 ansible_port=2222 ansible_user=ansible ansible_password=ansible123 ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[all:children]
local
webservers
```

### Configuration générale (`ansible.cfg`)

```ini
[defaults]
inventory        = inventaire/hosts.ini
host_key_checking = False
roles_path       = roles/

[privilege_escalation]
become        = False
become_method = sudo
become_user   = root
```

### Installation de sshpass + test de connexion

```bash
sudo apt install -y sshpass
ansible all -m ping
```

**Résultat attendu :**

```
localhost | SUCCESS => {"ping": "pong"}
node1     | SUCCESS => {"ping": "pong"}
```

---

## Étape 3 — Playbooks

### Objectif

Écrire des playbooks YAML pour automatiser l'installation de services sur les nœuds cibles.

### Playbook de validation (`playbooks/test.yml`)

```yaml
---
- name: Test Ansible de base
  hosts: local
  tasks:
    - name: Afficher un message
      debug:
        msg: "Ansible fonctionne sur {{ ansible_hostname }}"

    - name: Vérifier l'espace disque
      command: df -h
      register: disk_space

    - name: Afficher le résultat
      debug:
        var: disk_space.stdout_lines
```

```bash
ansible-playbook playbooks/test.yml
```

### Playbook Nginx (`playbooks/install_nginx.yml`)

```yaml
---
- name: Installer et configurer Nginx sur node1
  hosts: webservers
  become: true
  become_method: sudo
  vars:
    ansible_become_password: ansible123

  tasks:
    - name: Mettre à jour le cache apt
      apt:
        update_cache: yes

    - name: Installer Nginx
      apt:
        name: nginx
        state: present

    - name: Démarrer Nginx
      service:
        name: nginx
        state: started

    - name: Vérifier que Nginx tourne
      command: nginx -v
      register: nginx_version

    - name: Afficher la version de Nginx
      debug:
        var: nginx_version.stderr
```

```bash
ansible-playbook playbooks/install_nginx.yml
```

**Résultat attendu :**

```
PLAY RECAP
node1 : ok=6   changed=3   failed=0
nginx version: nginx/1.18.0 (Ubuntu)
```

---

## Étape 4 — Rôles Ansible

### Objectif

Organiser le code en rôles réutilisables pour une meilleure modularité.

### Création du rôle

```bash
ansible-galaxy init roles/nginx
```

### `roles/nginx/tasks/main.yml`

```yaml
---
- name: Mettre à jour le cache apt
  apt:
    update_cache: yes
  become: true

- name: Installer Nginx
  apt:
    name: nginx
    state: present
  become: true
  notify: Redémarrer Nginx

- name: Démarrer et activer Nginx
  service:
    name: nginx
    state: started
    enabled: yes
  become: true

- name: Déployer la page d'accueil personnalisée
  copy:
    src: index.html
    dest: /var/www/html/index.html
    mode: '0644'
  become: true
```

### `roles/nginx/handlers/main.yml`

```yaml
---
- name: Redémarrer Nginx
  service:
    name: nginx
    state: restarted
  become: true
```

### `roles/nginx/defaults/main.yml`

```yaml
---
nginx_port: 80
```

### `roles/nginx/files/index.html`

```html
<!DOCTYPE html>
<html>
<head><title>Mon Projet Ansible</title></head>
<body>
    <h1>Bienvenue sur node1</h1>
    <p>Cette page a été déployée automatiquement par un rôle Ansible !</p>
</body>
</html>
```

### Playbook principal (`playbooks/site.yml`)

```yaml
---
- name: Déployer Nginx via le rôle sur node1
  hosts: webservers
  become: true
  vars:
    ansible_become_password: ansible123
  roles:
    - nginx
```

### Exécution finale

```bash
ansible-playbook playbooks/site.yml
```

**Résultat attendu :**

```
PLAY RECAP
node1 : ok=5   changed=1   failed=0
```

---

## 🐛 Problèmes rencontrés et solutions

### Problème 1 — `Unable to locate package ansible`

**Symptôme :** `sudo apt install ansible` échoue, paquet introuvable.

**Cause :** Cache APT non à jour, ou dépôts manquants.

**Solution :**
```bash
sudo apt update
sudo apt install -y python3-pip
pip3 install ansible --break-system-packages
```

---

### Problème 2 — Pas de connexion Internet depuis la VM

**Symptôme :** `pip3 install ansible` échoue avec `Temporary failure in name resolution`.

**Cause :** Une adresse IP statique codée en dur dans le profil NetworkManager créait un conflit de routage, malgré le mode DHCP.

**Solution :**
```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
sudo nmcli connection modify "Wired connection 1" -ipv4.addresses ""
sudo nmcli connection modify "Wired connection 1" -ipv4.gateway ""
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

---

### Problème 3 — Dépendances circulaires entre paquets Kali

**Symptôme :** `apt upgrade` bloqué sur `pyinstaller-hooks-contrib ↔ pyinstaller ↔ python3-pyinstaller`.

**Cause :** Conflit de transition de paquets propre à Kali Linux rolling release, sans rapport avec Ansible.

**Solution :**
```bash
sudo dpkg --remove --force-remove-reinstreq --force-depends \
  python3-pyinstaller-hooks-contrib pyinstaller-hooks-contrib \
  pyinstaller python3-pyinstaller powershell-empire

sudo dpkg --configure --force-depends kali-linux-headless
sudo dpkg --configure --force-depends kali-linux-default
sudo dpkg --configure -a
sudo apt --fix-broken install
```

---

### Problème 4 — `Missing sudo password`

**Symptôme :** `ansible all -m ping` échoue avec `Task failed: Missing sudo password`.

**Cause :** Le fichier `ansible.cfg` forçait `become = True` globalement sans mot de passe sudo.

**Solution :** Passer `become = False` dans `ansible.cfg` et l'activer uniquement dans les playbooks qui en ont besoin, avec `ansible_become_password`.

---

### Problème 5 — Conflit de clés SSH après recréation d'un conteneur

**Symptôme :** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` lors de la connexion SSH.

**Cause :** Nouveau conteneur = nouvelle clé SSH d'hôte, mais l'ancienne est encore mémorisée dans `known_hosts`.

**Solution :**
```bash
ssh-keygen -f '/root/.ssh/known_hosts' -R '[127.0.0.1]:2223'
ssh-keygen -f '/root/.ssh/known_hosts' -R '[localhost]:2223'
```

---

### Problème 6 — Verrou apt résiduel après interruption

**Symptôme :** `Failed to lock /var/lib/apt/lists/` après un `Ctrl+C` pendant un playbook.

**Cause :** L'agent distant Ansible (AnsiballZ) est resté actif sur le nœud cible et tenait encore le verrou apt.

**Solution :**
```bash
# Dans le conteneur
ps aux | grep python
kill -9 <PID>
rm -f /var/lib/apt/lists/lock /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock
dpkg --configure -a
```

---

### Problème 7 — Conteneurs arrêtés après redémarrage de Docker

**Symptôme :** Tous les conteneurs en statut `Exited (255)` simultanément.

**Cause :** Redémarrage du service Docker hôte, qui entraîne l'arrêt de tous les conteneurs.

**Solution :**
```bash
sudo docker start node1
sudo docker exec -it node1 service ssh start
sudo docker exec -it node1 service nginx start
```

---

## ✅ Résultats obtenus

| Test | Commande | Résultat |
|---|---|---|
| Ansible installé | `ansible --version` | `ansible [core 2.20.3]` ✅ |
| Ping tous les nœuds | `ansible all -m ping` | `localhost \| SUCCESS`, `node1 \| SUCCESS` ✅ |
| Playbook Nginx | `ansible-playbook playbooks/site.yml` | `ok=5 failed=0` ✅ |
| Service HTTP | `ansible webservers -m uri -a "url=http://localhost:80"` | `status: 200` ✅ |
| Page personnalisée | `return_content=yes` | `Bienvenue sur node1` ✅ |

---

## 🔍 Commandes de vérification

```bash
# Vérifier qu'Ansible est installé
ansible --version

# Vérifier les conteneurs actifs
sudo docker ps

# Tester la connexion à tous les nœuds
ansible all -m ping

# Lancer le déploiement complet
ansible-playbook playbooks/site.yml

# Vérifier que Nginx répond
ansible webservers -m uri -a "url=http://localhost:80 return_content=yes"

# Voir les facts d'un nœud (informations système)
ansible node1 -m setup | grep ansible_distribution
```

---

## 🔄 Redémarrage après une session

Si tu redémarres ta VM ou si Docker redémarre, relance ces commandes :

```bash
sudo docker start node1
sudo docker exec -it node1 service ssh start
sudo docker exec -it node1 service nginx start
ansible all -m ping
```

---

## 🚀 Pistes d'amélioration

- **Ansible Vault** — Chiffrer les mots de passe stockés en clair dans les playbooks
- **Clés SSH** — Remplacer l'authentification par mot de passe par des clés SSH
- **Molecule** — Ajouter des tests automatisés pour valider les rôles
- **Templates Jinja2** — Rendre la configuration Nginx dynamique via des templates
- **CI/CD** — Intégrer les playbooks dans une pipeline GitHub Actions
- **Multi-nœuds** — Ajouter un nœud de base de données (MySQL/PostgreSQL)

---

## 🛠️ Technologies utilisées

| Outil | Version | Rôle |
|---|---|---|
| Ansible | 2.20.3 | Automatisation de l'infrastructure |
| Docker | 28.5.2 | Conteneurisation du nœud cible |
| Nginx | 1.18.0 | Serveur web déployé automatiquement |
| Kali Linux | 2026 | Système d'exploitation de la machine de contrôle |
| Ubuntu | 22.04 | Système du nœud cible (conteneur) |
| Python | 3.10 / 3.13 | Requis par Ansible |

---

## 📄 Licence

Ce projet est réalisé dans un cadre éducatif — libre d'utilisation et de modification.

---

*Projet réalisé dans le cadre d'un apprentissage DevOps — Automatisation d'infrastructure avec Ansible*
