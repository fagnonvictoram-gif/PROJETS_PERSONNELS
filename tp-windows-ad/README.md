# TP intégrateur : Administration système et réseau sous Windows

Déploiement d'un domaine Active Directory (`batiplus.local`) sur une VM Windows Server (VirtualBox, hébergée sur Ubuntu), avec un poste client Windows 11 Pro. Ce dépôt contient mes notes, mes commandes expliquées et mes captures, phase par phase.

## Architecture

| Machine | Rôle | Adresse |
|---|---|---|
| Routeur de poche MTN (sans SIM) | Réseau local, passerelle | 192.168.1.1 |
| SRV-AD01 (VM Windows Server, accès par pont) | AD DS, DNS, DHCP, fichiers | 192.168.1.250 |
| PC Windows 11 Pro | Client du domaine | DHCP (192.168.1.210 à 220) |

Le DHCP du routeur est désactivé : c'est SRV-AD01 qui distribue les adresses.

## Avancement

| Phase | Contenu | État |
|---|---|---|
| 0 | Réseau VirtualBox et liaison entre les 2 PC | Terminée |
| 1 | Active Directory, DNS, DHCP | En cours |
| 2 | OU, groupes, utilisateurs, jonction au domaine | À faire |
| 3 | Dossiers partagés et permissions NTFS | À faire |
| 4 | GPO, pare-feu, dépannage | À faire |

## Changement de réseau (19/11/2026)

Le TP a démarré sur le point d'accès du téléphone, puis a migré vers un routeur de poche dédié.

| | Avant (hotspot téléphone) | Après (routeur MTN) |
|---|---|---|
| Réseau | 172.21.211.0/24 | 192.168.1.0/24 |
| Passerelle | 172.21.211.95 | 192.168.1.1 |
| SRV-AD01 | 172.21.211.200 | 192.168.1.250 |
| DHCP | celui du téléphone | SRV-AD01 (routeur désactivé) |

**Pourquoi :** le hotspot consommait la connexion limitée du téléphone, et sa plage d'adresses pouvait changer à chaque redémarrage.

**Ce qui a été refait :** l'adresse IP, la passerelle et le DNS du serveur, puis l'enregistrement DNS de SRV-AD01 (`ipconfig /registerdns`) et le plan d'adressage.

**Captures :** `phase0et1reseau/captures/` (ancien réseau, périmé) et `phase0et1reseau/captures/Captures_des_modifications/` (réseau actuel).

## Structure du dépôt

```
tp-windows-ad/
├── README.md
├── docs/
├── phase0et1reseau/
├── phase2/ ... phase4/
```

Les mots de passe du TP ne figurent pas dans ce dépôt.

# Phase 1 : Active Directory, DNS et DHCP

**Objectif :** promouvoir SRV-AD01 en contrôleur de domaine `batiplus.local`, faire fonctionner le DNS et distribuer les adresses par DHCP.

## Réalisé

| Étape | Résultat |
|---|---|
| Installation des rôles AD DS, DNS, DHCP, fichiers | Rôles actifs (capture `Preuve_de_l_installation_des_roles.png`) |
| Promotion en contrôleur de domaine | Forêt `batiplus.local` créée |
| Passage du hotspot au routeur MTN | SRV-AD01 : `192.168.1.250`, passerelle `192.168.1.1` |
| DHCP du routeur désactivé | SRV-AD01 devient le seul serveur DHCP |
| Autorisation du DHCP dans AD | Serveur autorisé |
| Étendue `Reseau-Postes` | `192.168.1.210` à `192.168.1.220`, bail 8 h |
| Test client Windows 11 | IP `192.168.1.210`, suffixe `batiplus.local` |

## Configuration du DHCP

- Plage : `192.168.1.210` à `192.168.1.220`, masque `255.255.255.0`
- Option 003 (routeur) : `192.168.1.1`
- Option 006 (DNS) : `192.168.1.250`
- Option 015 (domaine) : `batiplus.local`
- Adresses fixes hors plage : serveur `.250`, Ubuntu `.196`

## Commandes utilisées

| Commande | Rôle |
|---|---|
| `Remove-NetIPAddress` / `Remove-NetRoute` | Supprimer l'ancienne IP et l'ancienne route par défaut |
| `New-NetIPAddress` | Définir l'IP fixe, le masque et la passerelle |
| `Set-DnsClientServerAddress` | Définir le serveur DNS de la carte |
| `ipconfig /registerdns` | Enregistrer la nouvelle IP dans le DNS |
| `ipconfig /release` et `/renew` | Abandonner puis redemander une adresse DHCP |
| `ipconfig /all` | Afficher la configuration complète (DHCP, DNS, suffixe) |
| `nslookup batiplus.local` | Tester la résolution du domaine |
| `Disable-NetAdapterBinding -ComponentID ms_tcpip6` | Désactiver l'IPv6 sur une carte |
| `Restart-Service dhcpserver` | Redémarrer le service DHCP |

## Problèmes rencontrés et leçons

1. **Compte administrateur** : sur un Windows Server en français, le compte s'appelle `BATIPLUS\Administrateur`, pas `Administrator` comme dans le sujet.
2. **« Réseau non identifié »** : après le changement de routeur, la VM gardait l'ancienne IP. Il a fallu reconfigurer IP, passerelle, DNS et nettoyer l'enregistrement DNS.
3. **Ping OK mais DNS KO** : le client interrogeait un DNS IPv6 annoncé par le routeur (`fe80::1234`) au lieu du serveur. Diagnostic : `nslookup batiplus.local 192.168.1.250` répondait correctement, ce qui prouve que le serveur DNS était sain. Solution : désactiver l'IPv6 sur la carte Wi-Fi du client.
4. **Dépendance du DHCP** : le serveur DHCP tourne dans une VM hébergée par un PC qui dépend de ce DHCP. Le PC hôte doit donc avoir une **IP fixe**. En entreprise, serveurs et équipements réseau sont en IP fixe, seuls les postes utilisent le DHCP.

## Captures

Voir `../phase0et1reseau/captures/Captures_des_modifications/`.

## Limites du lab

Le routeur n'a pas de carte SIM : pas d'Internet. Le redirecteur DNS vers `8.8.8.8` du sujet n'est donc pas testé.


# Phase 2 : annuaire et jonction au domaine

**Objectif :** structurer l'annuaire (OU, groupes, utilisateurs) et joindre le poste Windows 11 au domaine `batiplus.local`.

## Réalisé

| Étape | Résultat |
|---|---|
| OU `BatiPlus` avec `Direction`, `Administration`, `Etudes`, `Postes` | Créées dans `dsa.msc` |
| Groupes `GRP_Direction`, `GRP_Administration`, `GRP_Etudes` | Globaux, de sécurité |
| 4 utilisateurs (`mlefevre`, `sbernard`, `cpetit`, `troux`) | Chacun dans son OU et son groupe |
| Jonction du Windows 11 au domaine | Réussie avec `BATIPLUS\Administrateur` |
| Rangement du PC dans l'OU `Postes` | Déplacé depuis le conteneur `Computers` |
| Test des sessions | Connexions réussies avec les comptes du domaine |

## Ce que j'ai compris

- Une **OU** est un dossier de l'annuaire qui sert à ranger les objets et à leur appliquer des GPO.
- On donne les droits aux **groupes**, jamais aux personnes.
- Un PC dans `Computers` ne reçoit aucune GPO ciblée : on le range dans une OU.

## Problèmes rencontrés

1. **Heure de la VM** : elle affichait le 19/11 au lieu du 30/11, car la VM restaurée n'avait pas de source de temps. Kerberos refuse plus de 5 minutes d'écart. Correction avec `Set-Date`, puis contrôle avec `w32tm /stripchart`.
2. **Format de date** : `Set-Date "30/11/2026"` échoue sur une console en anglais (format mois/jour). Le format ISO `2026-11-30 12:00:00` fonctionne partout.

## Captures

Voir `../phase2/captures/`.
