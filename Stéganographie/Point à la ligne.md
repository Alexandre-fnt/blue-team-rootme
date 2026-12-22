<img src="../Images/bannieres/steganographie.svg" alt="Stéganographie" width="100%">

# Point à la ligne

| Difficulté estimée | Technique | Outil | Parade clé |
| :--- | :--- | :--- | :--- |
| Facile | Observation d’une image | Aucun, à l’œil nu | Limiter l’accès aux données et les canaux de sortie |

## Description du challenge

Ce [challenge](https://www.root-me.org/fr/Challenges/Steganographie/Point-a-la-ligne) consiste à retrouver un message caché dans une image.

## Principe de la faille

La stéganographie ne rend pas un message illisible, elle cache son existence. Ici, rien n’est chiffré ni dissimulé dans les données du fichier : le message est visible par tous, mais il se fond dans un contenu qui paraît normal. Sa seule protection est que personne ne pense à le chercher.

## Indice

Pas besoin d’outil : prends le temps de regarder les petits détails de l’image, même ceux qui semblent être à leur place.

## Ce que j'ai appris

Un message caché n’a pas besoin de technique compliquée : une simple convention entre deux personnes suffit, et un outil automatique a peu de chances de la voir.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

La règle de lecture est remplacée par `[masqué]`.

1. **Observation :** j’ai cherché dans l’image un détail qui pouvait servir de repère : `[masqué]`.
2. **Règle de lecture :** à chaque repère correspond un caractère à relever : `[masqué]`.
3. **Exception :** un des repères ne suit pas la règle et doit être ignoré : `[masqué]`.
4. **Résultat :** les caractères relevés, mis bout à bout, donnent le flag.

</details>

## Analyse Blue Team

En entreprise, le même procédé peut servir à faire sortir une information dans un document ou une image d’apparence banale.

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Ne pas compter uniquement sur les outils automatiques : ils cherchent des mots-clés, des signatures ou des anomalies dans le fichier, pas une convention de lecture.
- Surveiller le contexte plutôt que le contenu : envois inhabituels d’images ou de documents vers l’extérieur, volume, horaires, destinataires.
- Corréler ces envois avec les accès récents à des données sensibles.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Limiter l’accès aux données sensibles au strict nécessaire : une personne ne peut pas cacher une information qu’elle n’a pas.

- Restreindre les canaux de sortie : messageries personnelles, partage de fichiers en ligne, supports USB.
- Classifier les documents et encadrer leur envoi à l’extérieur.
- Garder en tête que supprimer les métadonnées ou recompresser une image n’efface pas un message inscrit dans son contenu visible.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Conserver le fichier original et son empreinte (hash) avant toute analyse.
- Faire examiner le contenu par une personne, en plus des outils.
- Rechercher les autres fichiers échangés entre les mêmes interlocuteurs.
- Identifier l’information sortie, puis révoquer les accès ou changer les secrets concernés.

---

[← TELNET - Authentification](../R%C3%A9seau/TELNET%20-%20authentification.md) · [Sommaire](../README.md) · [HTML - Boutons désactivés →](../Web-Client/HTML%20-%20Boutons%20d%C3%A9sactiv%C3%A9s.md)
