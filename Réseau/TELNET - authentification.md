<img src="../Images/bannieres/reseau.svg" alt="Réseau" width="100%">

# TELNET - Authentification

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse d’une capture réseau | Wireshark | SSH |

## Description du challenge

Ce challenge repose sur l’analyse d’un échange Telnet non chiffré capturé dans un fichier réseau. L’objectif est de retrouver le mot de passe utilisé par l’utilisateur.

## Principe de la faille

Telnet transmet en clair tout ce que l’utilisateur tape. Une simple capture du trafic suffit pour relire toute la session.

## Indice

Un paquet seul ne dit pas grand-chose. Et si tu relisais toute la session ?

## Ce que j'ai appris

Avec un accès distant non chiffré, toute la session est exposée, pas seulement le mot de passe.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Les informations de connexion sont remplacées par `[masqué]`.

1. **Ouverture de la capture dans Wireshark :** le fichier contient une communication entre un client et un serveur Telnet.
2. **Analyse du protocole :** Telnet ne chiffre rien, donc les identifiants passent en clair.
3. **Reconstitution de la session :** j’ai suivi le flux TCP, qui montre directement ce que tape l’utilisateur.
4. **Extraction du mot de passe :** j’ai repéré dans le flux l’identifiant `[masqué]` et le mot de passe `[masqué]`, saisis manuellement.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Analyse des flux réseau montrant une connexion en Telnet.
- Détection de credentials transmis en clair via IDS (Snort, Suricata).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Éviter Telnet : utiliser SSH à la place, qui chiffre l’ensemble des communications.

- Désactiver le service Telnet sur les machines.
- Bloquer le port 23 (par défaut pour Telnet) au niveau du pare-feu.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Identifier les hôtes utilisant Telnet et les migrer vers SSH.
- Changer immédiatement les identifiants transmis si compromission possible.
- Mettre en place une politique de sécurité interdisant l’usage de Telnet en environnement de production.

---

[← SSL - Échange HTTP](../R%C3%A9seau/SSL%20-%20Echange_HTTP.md) · [Sommaire](../README.md) · [HTML - Boutons désactivés →](../Web-Client/HTML%20-%20Boutons%20d%C3%A9sactiv%C3%A9s.md)
