# Mise en page des menus en français

Le français est plus long que le japonais, et l’interface du jeu est dessinée pour le japonais : des boutons coupent leur texte avec des points de suspension, des titres débordent, et la narration sur écran noir ne revient pas à la ligne d’elle-même. Le jeu compte sur les retours à la ligne écrits dans le texte japonais.

Le patcher corrige ces cas en modifiant quelques réglages des textes TextMeshPro, dans les prefabs d’interface du jeu. Les règles sont dans `fr/ui-layout.json` ; elles ne contiennent aucun fichier du jeu, seulement des noms d’objets et des valeurs.

## Le fichier de règles

`assets` associe le chemin d’un prefab (en minuscules, tel que l’index des bundles le donne) à une liste de règles :

```json
{
  "object": "cellCommonDialogButtonShort/toggle_select/*/txt_content",
  "count": 2,
  "text": { "m_enableAutoSizing": 1, "m_fontSizeMin": 15, "m_fontSizeMax": 22 },
  "why": "Choix de dialogue courts : le texte rétrécit au lieu de finir en points de suspension."
}
```

- `object` désigne les textes visés par leur chemin dans la hiérarchie du prefab. `*` remplace n’importe quelle suite de caractères.
- `count` est le nombre d’objets attendu. La fabrication s’arrête si le prefab a changé et ne correspond plus.
- `text` modifie le composant TextMeshPro, `rect` le RectTransform de l’objet (`m_SizeDelta.x` pour la largeur).
- `fitter` modifie le ContentSizeFitter du même objet. Tant qu’il fait suivre le texte au cadre (`m_HorizontalFit` ou `m_VerticalFit` à 2), la taille automatique ne joue jamais : le mettre à 0 et fixer la taille dans `rect`.
- `when_text` limite la règle à l’objet dont le texte d’origine est celui-ci (textes japonais écrits dans le prefab).
- `why` dit ce que la règle corrige.

Les réglages utilisés :

| Réglage | Effet |
|---|---|
| `m_enableAutoSizing`, `m_fontSizeMin`, `m_fontSizeMax` | Le texte rétrécit entre ces deux tailles pour tenir dans son cadre. |
| `m_enableWordWrapping` | Retour à la ligne automatique en bout de cadre. |
| `m_characterSpacing`, `m_lineSpacing` | Espacement des lettres et interligne, réglés pour le japonais. |
| `m_SizeDelta.x` | Largeur du cadre. |

## Fabrication

Les fichiers du jeu sont chiffrés : la fabrication se fait sur une machine qui a le jeu et la clé UnityCN, avec les scripts locaux de `work/ui-layout/` (ignorés par Git). Le script relit chaque bundle d’origine, applique les règles, le recompresse sans chiffrement et le complète par des zéros jusqu’à la taille de son emplacement. Il produit un fichier `.bundle` par segment et `segments.json`, que le patcher distribue dans `static-fr/`.

Le patcher vérifie le SHA-256 de chaque archive d’origine et les CRC du manifeste actif avant de poser un segment. Une archive qui ne correspond plus, après une mise à jour du jeu, reste en japonais d’origine, et le patcher l’indique. Le même mécanisme pose la table des menus fixes, voir [static-ui-maintenance.md](static-ui-maintenance.md).

Après une mise à jour du jeu, il faut refaire l’index des bundles, vérifier que chaque règle trouve encore ses objets, puis refaire le pack.

## Choix de dialogue : le correctif à chaud

Le jeu coupe le texte des choix de dialogue dans son code (`Lens.Gameplay.UI.CellInteractItem.ClampInteractText`) : un retour à la ligne tous les 15 caractères, sans regarder les espaces, et `...` au-delà de 30. Aucune donnée ne règle ces longueurs.

Le jeu embarque le système de correctif à chaud de HybridCLR, sans jamais l’appeler sur ce build. Le patcher pose donc, dans `fr/ui-layout.json` (`calls`), un appel à `CsHotfix.ApplyHotfix2` sur l’événement `m_OnCameraLive` de la caméra du monde. Le chargeur lit alors un paquet que le patcher dépose dans `StreamingAssets/CodeRes/HybridCLR/HotfixDlls` : un manifeste et une petite DLL qui remplace `ClampInteractText`. Le texte reste entier et TextMeshPro revient à la ligne entre les mots. `GameAssembly.dll` n’est pas modifié, et le patcher ne pose rien si son empreinte n’est pas celle du build prévu.

Les choix affichés avant la première arrivée dans le monde ouvert (prologue) gardent la coupe d’origine.
