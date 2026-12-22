<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTTP - Filtrage IP

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Contournement d’un filtrage par IP | Requête HTTP modifiée | Vérifier l’adresse source réelle |

## Description du challenge

Ce challenge consiste à contourner un filtrage d’IP sur un intranet restreint. L’accès est refusé aux utilisateurs extérieurs au réseau local, sauf authentification.

## Principe de la faille

L’application décide qui a le droit d’entrer en se basant uniquement sur l’adresse IP. Si elle lit cette adresse dans une information envoyée par le client, n’importe qui peut se faire passer pour une machine du réseau interne.

## Indice

Comment le serveur connaît-il ton adresse IP ? Et qui lui fournit cette information ?

## Ce que j'ai appris

Une information envoyée par le client peut toujours être falsifiée, donc elle ne prouve pas une identité.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le nom de l’en-tête et la valeur utilisée sont remplacés par `[masqué]`.

1. **Observation :** l’application se base uniquement sur l’adresse IP de l’utilisateur pour restreindre l’accès.
2. **Modification de la requête :** j’ai ajouté à la requête HTTP un en-tête `[masqué]` contenant une adresse IP interne, `[masqué]`.
3. **Envoi et vérification :** j’ai envoyé la requête, puis cherché un message de validation dans la réponse. La restriction était contournée.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les requêtes HTTP avec un en-tête modifiant l’adresse IP.
- Analyser les logs pour détecter des accès inhabituels depuis des adresses internes simulées.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne pas se fier aux en-têtes HTTP injectés par l’utilisateur.

- Utiliser l’adresse source réelle de la requête et non un en-tête potentiellement manipulé.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Mettre en place un WAF pour bloquer les requêtes contenant des en-têtes suspects.
- Appliquer des règles de filtrage réseau basées sur des listes blanches d’IP autorisées au lieu de s’appuyer sur des en-têtes HTTP.
- Auditer régulièrement les mécanismes d’authentification et de filtrage d’IP.

---

[← HTTP - Directory indexing](../Web-Serveur/HTTP-Directory%20indexing.md) · [Sommaire](../README.md) · [HTTP - User-Agent →](../Web-Serveur/HTTP-User_agents.md)
