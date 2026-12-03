# EmbedMedia

[![Release](https://img.shields.io/github/v/release/franck-paul/EmbedMedia)](https://github.com/franck-paul/EmbedMedia/releases)
[![Date](https://img.shields.io/github/release-date/franck-paul/EmbedMedia)](https://github.com/franck-paul/EmbedMedia/releases)
[![Issues](https://img.shields.io/github/issues/franck-paul/EmbedMedia)](https://github.com/franck-paul/EmbedMedia/issues)
[![License](https://img.shields.io/github/license/franck-paul/EmbedMedia)](https://github.com/franck-paul/EmbedMedia/blob/main/LICENSE)

## Présentation

Permet d’intégrer dans un billet des médias externes à partir de leur URL, en s’appuyant sur le protocole oEmbed.

> oEmbed est un format qui permet à un site tiers d’intégrer le contenu correspondant à une URL. Cette API simple permet d’afficher un contenu (photo, vidéo, etc.) lorsqu’un utilisateur publie un lien vers cette ressource, sans que le site ait à analyser lui-même la page correspondante. (<https://oembed.com/>)

## Informations techniques

Le plugin utilise si possible une liste prédéfinie d’API oEmbed (YouTube, Vimeo, Flickr, …). Sinon, il tente de découvrir le point d’entrée de l’API oEmbed à partir de la réponse obtenue pour l’URL du média.

Remarque : ce plugin remplace `externalMedia`, qui nécessite désormais une clé d’API payante, et `noembedMedia`, dont la liste de points d’entrée oEmbed est limitée. Ces deux anciens plugins reposaient sur des services tiers.

## Activer le blog comme fournisseur oEmbed

Le blog peut être activé comme fournisseur oEmbed (voir les paramètres du blog). Le point d’entrée de l’API oEmbed sera alors ajouté à l’en-tête des pages de billets et de pages.

Le code HTML fourni pour le billet (si le blog est activé comme fournisseur oEmbed) est placé dans un élément `div.oembed`. Celui-ci contient un `blockquote` avec le contenu du billet (extrait et corps) et un élément `p.oembed_src` avec l’auteur et un lien sur le titre du billet.

Vous devrez peut-être ajouter des styles à `[div].oembed` et `[p].oembed_src`.

## Améliorations possibles

- Utiliser <https://oembed.com/providers.json> comme source des points d’entrée des API oEmbed.
