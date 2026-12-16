# atelier-docker-dhcp-dns
Atelier de l'EPSI du 16 décembre 2026

## Votre LAB: 1 VM et 2 LXC

2xx-atelier-srv
Une VM Debian13 sur le Proxmox avec les caractéristiques suivantes :
- 2 cores
- 1 Go de RAM
- 10 Go de stockage
- 2 cartes réseaux (WAN, LAN)
- user : docker

2xx-atelier-cli-01
2xx-atelier-cli-02
Deux LXC sur le Proxmox avec les caractéristiques suivantes :
- Template debian13
- 1 core
- 512 Mo de RAM
- 5 Go de stockage
- 1 carte réseau (LAN)

## Étape 2 : Paramétrage de la VM

Vous allez avoir un numéro d'attribué qui vous permettra de vous connecter à la VM.
Depuis son PC en ssh :
```bash
ssh docker@192.168.100.2xx
```
Installation du paquet sudo
Paramétrage de la carte réseau LAN, modification du fichier /etc/network/interfaces :
```bash
allow-hotplug <nom interface LAN>
iface <nom interface LAN> inet static
  address x.x.x.x./24
  dns-nameservers x.x.x.x
  dns-domain votredomain.local
```

Installation de docker engine : [Site docker](https://docs.docker.com/engine/install/debian/)

## Etape 3 : Déployer les serveurs DNS et DHCP
DNS : Domain Name System
DHCP : Dynamic Host Configuration Protocol

Création des répertoires pour accueillir les fichiers de configurations avec la commande mkdir
```bash
docker-lab/
├── dhcp
│   ├── dhcpd.conf
├── dns
│   ├── named.conf
│   └── zones
│       ├── db.100.168.192.aswr.lab
│       └── db.aswr.lab
└── docker-compose.yml
```
Créer le fichier docker-compose.yml
Créer les fichiers de configurations pour DNS et DHCP (présent dans le dossier docker-lab).

## Bonus : Internet sur les LXC

### Mise en place du forwarding ipv4
```bash
sudo tee /etc/sysctl.d/01-router.conf <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
```
```bash
sudo sysctl --system
sudo sysctl net.ipv4.ip_forward
```
### Mise en place de la règle de NAT
```bash
sudo iptables -t nat -A POSTROUTING -o <nom interface WAN> -j MASQUERADE
sudo iptables -t nat -A POSTROUTING -s <x.x.x.x/24> -o <nom interface WAN> -j MASQUERADE
```

## Bonus 2 : créer un repo git sur votre compte et push le code

### Sur github

Connectez vous à votre compte github
Ajouter une clé ssh générée depuis votre poste.

ssh-keygen -t ed25519 -C "votre email"
Copier la clé public dans votre compte

Créer un repo privé, le cloner sur votre poste puis add votre code, commit et push 
