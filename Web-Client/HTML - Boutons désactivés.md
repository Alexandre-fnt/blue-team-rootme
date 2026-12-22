<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# HTML - Boutons désactivés

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Modification de la page dans le navigateur | Outils de développement | Vérification côté serveur |

## Description du challenge

Un formulaire est présent sur la page, mais il est impossible d’interagir avec les champs d’entrée. Le but est de trouver un moyen de contourner cette restriction.

## Principe de la faille

Le blocage du formulaire n’existe que dans la page affichée par le navigateur. Or le visiteur contrôle son navigateur : il peut modifier la page avant d’envoyer le formulaire. Si le serveur ne revérifie rien, la restriction ne protège rien.

## Indice

Qui décide que ce bouton est bloqué : le serveur ou ton navigateur ?

## Ce que j'ai appris

Une restriction appliquée côté client aide l’utilisateur, elle ne protège pas l’application.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

L’élément du code qui bloque le formulaire est remplacé par `[masqué]`.

1. **Inspection du code source :** j’ai ouvert les outils de développement du navigateur (`F12` ou `Ctrl + Shift + I`) et repéré ce qui rendait les champs inutilisables : `[masqué]`.

   <img src="../Images/html-boutons-desactives.png" alt="Code du formulaire, élément bloquant masqué">

2. **Modification du code HTML :** j’ai modifié cet élément directement dans la page affichée.
3. **Validation :** le formulaire était de nouveau utilisable, et n’importe quelle entrée suffisait.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les modifications DOM effectuées via les outils de développement.
- Activer des alertes en cas de soumission suspecte de formulaire désactivé.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Implémenter des vérifications côté serveur pour empêcher la soumission de champs normalement désactivés.

- Utiliser JavaScript pour réactiver dynamiquement les champs seulement pour les utilisateurs authentifiés.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Journaliser toute tentative d’interaction avec un formulaire désactivé.
- Bloquer les soumissions suspectes et avertir les administrateurs.

---

[← TELNET - Authentification](../R%C3%A9seau/TELNET%20-%20authentification.md) · [Sommaire](../README.md) · [JavaScript - Authentification →](../Web-Client/Javascript%20-%20Authentification.md)
