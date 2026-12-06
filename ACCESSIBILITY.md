# Accessibilité

Les logiciels FeBe sont faits pour l'atelier et pour la classe, donc pour des publics variés : élèves, enseignants, makers débutants ou confirmés. Nous voulons qu'un maximum de personnes puissent s'en servir, et nous préférons dire franchement où nous en sommes plutôt que promettre ce qui n'est pas vérifié.

## Où nous en sommes

Aucun audit d'accessibilité n'a été mené. Les logiciels FeBe ne sont déclarés conformes à **aucune norme** (ni RGAA, ni WCAG). Cette page décrit l'état réel, logiciel par logiciel quand c'est utile, et sera mise à jour à chaque progrès.

## Environnements pris en charge

- **Système** : Windows 10 et 11, 64 bits.
- **Interface** : MakerCraft, Isel Jog, c2d_to_nc et UIdeCraft sont écrits en Rust avec la bibliothèque egui. GravéoCraft est une application web empaquetée (Tauri).
- **Langue** : l'interface est en français. Les dépôts, les annonces et les résumés sont aussi en anglais.

## Ce qui existe déjà (MakerCraft)

- **Thème sombre ou clair**, au choix dans les Options.
- **Taille d'affichage** : l'interface suit la mise à l'échelle de Windows, et les raccourcis Ctrl + plus, Ctrl + moins et Ctrl + 0 agrandissent ou réduisent l'ensemble. Ce zoom vient d'egui et n'a pas été essayé sur tous les écrans : certaines zones peuvent mal s'agencer à fort grossissement.
- **Clavier** : Échap ferme les fenêtres et annule, Entrée valide (et ouvre la boîte des cotes en dessin), Ctrl + Z / Ctrl + Y annulent et rétablissent, Ctrl + O ouvre un projet et Ctrl + S l'enregistre (atelier CNC), Suppr efface la sélection du dessin, F1 ouvre l'aide de l'écran en cours. La machine se déplace aussi aux flèches et aux touches Page précédente / suivante. Tab passe d'un champ à l'autre dans les formulaires.
- **Messages clairs** : les alarmes et erreurs des machines Grbl sont expliquées en français, avec la cause probable et quoi faire. Les assistants avancent étape par étape, avec une consigne et une aide à chaque étape.
- **Aucune limite de temps** pour lire ou répondre, sauf pendant un usinage, où la machine elle-même impose son rythme.

## Limites connues

- **Lecteurs d'écran** : egui expose une partie de l'interface aux technologies d'assistance de Windows (par AccessKit), mais beaucoup d'éléments sont dessinés à la main (ruban, plan de dessin, vues 2D et 3D, tuiles, aperçus) et ne sont **pas lus**. MakerCraft n'est pas utilisable aujourd'hui avec un lecteur d'écran.
- **Navigation au clavier incomplète** : le ruban, les listes et le dessin demandent encore la souris. L'ordre de passage avec Tab n'a pas été vérifié partout.
- **Couleurs** : certaines informations passent surtout par la couleur (état de la machine, badges, parcours). Les contrastes n'ont pas été mesurés, en particulier dans le thème sombre.
- **Taille du texte** : il n'y a pas encore de réglage de la taille des caractères seule, en dehors du zoom général.
- **Fenêtre** : MakerCraft demande au moins 1280 x 720 pixels ; à fort zoom, cette taille minimale peut gêner sur un petit écran.
- **Langue** : pas encore de traduction de l'interface.

## Signaler une difficulté

Si quelque chose vous empêche ou vous gêne pour utiliser un logiciel FeBe, dites-le-nous, même brièvement :

- par courriel à l'adresse du logiciel (`makercraft@fe-be.fr`, `iseljog@fe-be.fr`...) ou à [contact@fe-be.fr](mailto:contact@fe-be.fr), avec « Accessibilité » dans l'objet ;
- ou par une issue dans le dépôt concerné.

Précisez si possible la version (À propos > « Copier les informations de version »), l'écran ou l'étape en cause, et l'aide technique que vous utilisez (lecteur d'écran, loupe, clavier seul, contraste élevé...). Chaque signalement est lu et pris en compte dans la suite des développements.

*English: FeBe software has not been audited and claims no WCAG compliance. MakerCraft offers dark and light themes, follows Windows scaling, supports Ctrl + / Ctrl - zoom and common keyboard shortcuts, but most of its interface is custom-drawn and not exposed to screen readers yet. Please report any barrier to contact@fe-be.fr or in an issue.*
