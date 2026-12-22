<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# HTML - Boutons désactivés

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Suppression de l’attribut `disabled` | Outils de développement | Vérification côté serveur |

## Description du challenge

Un formulaire est présent sur la page, mais il est impossible d’interagir avec les champs d’entrée. Le but est de trouver un moyen de contourner cette restriction.

## Méthode d'attaque

1. **Inspection du code source** :
   - Ouvrir les outils de développement du navigateur (`F12` ou `Ctrl + Shift + I`).
   - Localiser les champs d’entrée désactivés (`disabled`).

   <img src="../Images/html-boutons-desactives.png" alt="Champs du formulaire portant l’attribut disabled">

2. **Modification du code HTML** :
   - Supprimer l’attribut `disabled` dans le code HTML.
   - Valider le formulaire avec n’importe quelle entrée.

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
