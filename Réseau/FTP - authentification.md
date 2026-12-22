<img src="../Images/bannieres/reseau.svg" alt="Réseau" width="100%">

# FTP - Authentification

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse d’une capture réseau | Wireshark | FTPS ou SFTP |

## Description du challenge

Ce challenge repose sur l’analyse d’un échange FTP non chiffré capturé dans un fichier réseau. L’objectif est de retrouver le mot de passe utilisé par l’utilisateur.

## Principe de la faille

FTP ne chiffre rien : ni les fichiers, ni la connexion. Quelqu’un qui capture le trafic voit donc passer les identifiants tels quels.

## Indice

Lis l’échange comme une conversation entre le client et le serveur.

## Ce que j'ai appris

Un protocole ancien qui fonctionne encore n’est pas pour autant un protocole sûr.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Les commandes du protocole qui contiennent la réponse sont remplacées par `[masqué]`.

1. **Ouverture de la capture dans Wireshark :** le fichier contient une communication entre un client et un serveur FTP.
2. **Analyse du protocole :** l’échange passe en clair sur TCP, sans le chiffrement qu’apporterait FTPS.
3. **Reconstitution de l’échange :** j’ai suivi le flux TCP pour lire la conversation dans l’ordre. On y voit les commandes `[masqué]` envoyées par le client.
4. **Extraction du mot de passe :** il apparaît directement dans le flux.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Analyse des logs réseau ou des captures pour détecter l'utilisation de FTP en clair.
- Détection d’envois non chiffrés de credentials via IDS (Snort, Suricata).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Éviter FTP : préférer FTPS ou SFTP pour chiffrer les identifiants et les transferts.

- Bloquer les ports FTP (21) si non utilisés.
- Mise en place de politiques de sécurité pour interdire les protocoles non sécurisés.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Informer les utilisateurs et administrateurs sur les risques liés à FTP.
- Supprimer ou restreindre les accès FTP en faveur de protocoles sécurisés.
- Rechercher d’éventuelles fuites d’identifiants et forcer leur changement.

---

[← Authentification Twitter](../R%C3%A9seau/Authentification%20twitter.md) · [Sommaire](../README.md) · [SSL - Échange HTTP →](../R%C3%A9seau/SSL%20-%20Echange_HTTP.md)
