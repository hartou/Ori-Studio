# Foire aux questions

[Langues de la FAQ](../README.md) | [English](../en/README.md)

## Où télécharger Ori Studio et vérifier ma version ?

Utilisez les [versions officielles](https://github.com/hartou/Ori-Studio/releases)
et lisez les notes de la version que vous souhaitez installer. Les préversions
y figurent aussi : un lien « latest » ne sélectionne pas nécessairement la
préversion recherchée. Le [guide de téléchargement](../../README.md#download)
présente les exigences Windows et la vérification du fichier d'installation.

Dans un signalement, indiquez la version complète d'Ori Studio installée. Si un
client MCP intervient, ajoutez son nom et sa version. Si une information manque,
écrivez « inconnue ». La documentation de la branche principale peut décrire
des travaux plus récents : elle ne prouve pas qu'une fonction est disponible
dans votre version installée.

## Que faut-il mettre dans le prompt, le compte rendu et les fichiers produits ?

Le **prompt** décrit la demande approuvée et les conditions initiales. Le
**compte rendu** distingue le résultat attendu du résultat réel, puis présente
les vérifications et les limites. Le dossier **output** contient les fichiers
réellement produits, par exemple un document modifiable et les aperçus ou
exports créés séparément.

Conservez ces éléments dans le même dossier d'exemple. Une demande n'est pas
un résultat vérifié, et une capture n'est pas une source modifiable. Distinguez
les étapes manuelles de celles réalisées par un agent ou via MCP. Consultez le
[guide des exemples](../../examples/README.md) et ses modèles par langue.
La collection initiale contient uniquement des modèles, pas de cas terminés.

## Comment savoir si un exemple a réellement fonctionné ?

Lisez le résultat réel et les vérifications, pas seulement le prompt ou l'aperçu.
Un compte rendu utile indique les versions utilisées, explique les contrôles,
lie les fichiers inclus et signale ce qui reste à vérifier. Un modèle marqué
« Non exécuté » ne démontre pas qu'une fonction a été testée.

Les contrôles ne sont pas interchangeables. Un examen visuel peut révéler du
texte coupé, sans prouver que le document modifiable se rouvre correctement.
Une sauvegarde réussie ne prouve pas qu'un export distinct a réussi. L'aptitude
à l'impression nécessite ses propres vérifications : une maquette convaincante
ne suffit pas.

## Pourquoi un agent ne trouve-t-il pas un outil ou ne peut-il pas l'utiliser ?

Plusieurs causes sont possibles : une version installée différente, une
description ambiguë, une fonction non implémentée ou une autorisation que
l'utilisateur n'a pas activée. Ces situations ne doivent pas toutes être
classées comme des outils manquants.

Commencez par les définitions annoncées par le serveur connecté et relevez le
nom exact de l'outil ainsi qu'un code d'erreur sans information privée.
N'élargissez pas l'accès aux fichiers et ne contournez pas une restriction.
Si la fonction existe mais que ses arguments ou limites sont mal expliqués,
utilisez le formulaire de documentation. Si elle semble absente, utilisez
celui des outils manquants et indiquez vos recherches. Le
[guide de signalement](../../CONTRIBUTING.md) explique ces catégories.

## Que faire si une opération expire, puis modifie le document plus tard ?

Un délai dépassé peut signifier que l'appelant a cessé d'attendre alors que
l'application continuait son travail. Cela ne prouve ni une annulation ni
l'absence de modification. Répéter immédiatement l'opération peut créer des
doublons ou appliquer deux fois une transformation.

Examinez le document avant de décider de l'action suivante. Notez si les objets
ou modifications attendus sont apparus et ce qui reste incertain. Pour signaler
le problème, indiquez l'outil, la version, un code d'erreur sans donnée privée
et le résultat observé ensuite, si possible avec une reproduction synthétique.
Ne publiez pas un document complet ou un journal de session pour expliquer
ce délai dépassé.

## Un agent peut-il publier automatiquement des retours ou des créations ?

Ces dossiers et formulaires n'activent aucun signalement automatique. Un agent
peut préparer un brouillon, mais avant de publier un ticket ou un commentaire
en votre nom, il doit vous montrer le contenu public exact, la destination et
les pièces jointes, puis obtenir votre accord explicite.

L'accord pour créer une réalisation n'autorise pas à publier son prompt, ses
images ou la conversation. Vérifiez le contenu visible et les métadonnées,
retirez les informations privées et privilégiez les exemples synthétiques.
Sans connexion GitHub autorisée, l'agent doit vous laisser un brouillon à
soumettre vous-même. Consultez la
[liste de confidentialité](../../CONTRIBUTING.md#public-report-privacy-checklist)
avant de publier un ticket ou de proposer un exemple.

## Ces pages sont-elles accessibles via MCP, et où sont les sources GPL ?

Ces pages sont hébergées dans le dépôt GitHub public. Leur présence sur le Web
ne les expose pas automatiquement comme ressources MCP : la découverte de
documentation et le signalement automatique avec consentement sont des étapes
ultérieures. Un agent peut consulter un lien fourni si son client le permet,
sans prétendre qu'une ressource MCP existe simplement parce qu'une page existe.

La publication des sources couvertes par la GPL constitue aussi une étape
distincte. Consultez le [statut de publication des sources](../../README.md#gpl-covered-source)
et les notes de la version concernée. La documentation, les prompts d'exemple
et les fichiers produits ne remplacent pas le code source correspondant
à une application distribuée.
