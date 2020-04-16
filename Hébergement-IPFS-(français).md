# À propos d'IPFS
Le Système de Fichiers InterPlanétaire ("InterPlanetary File System", IPFS) est un système de fichiers pair-à-pair distribué mondial.

Il fonctionne en référençant les fichiers par des identifiants uniques, un hash calculé à partir du contenu du fichier et non son nom. Si plusieurs ordinateurs autour du monde partage le même fichier, ils utiliseront le même hash, et l'utilisateur qui demande ce fichier pourra le récupérer depuis les serveurs les plus proches. Chaque modification, même infime, produira un hash complètement différent.

[En savoir plus sur IPFS](https://ipfs.io/)

## Hébergement de La Boîte à Dons
Dans l'application, les métadonnées d'une Cause (nom, description, preuve d'identité, portefeuille, site Internet, wikipedia, réseaux sociaux et traductions) sont enregistrées sur IPFS. Les hashs générés, qui ne font références qu'à ces métadonnées, sont ensuite enregistrés dans la blockchain, pour garantir leur immuabilité.
Nous considérons alors que, tant que le fichier est accessible sur le réseau IPFS (aussi longtemps qu'au moins 1 ordinateur partage ce fichier), son intégrité est vérifiée.

Le frontend de La Boîte à Dons, c'est-à-dire l'application que vous visitez actuellement, est également hébergé sur IPFS, rendant le site plus rapide à accéder, plus résistant contre la censure, et accessible tant qu'au moins un noeud souhaite le partager.
Le nom de domaine point vers la passerelle gratuite IPFS de Cloudflare, mais le site est accessible en visitant le hash IPFS depuis toutes les passerelles IPFS, même une hébergée localement.
Le site est hébergé grâce à un [bucket Textile](https://blog.textile.io/tag/buckets/), un service d'hébergement automatique sur IPFS lors d'une mise à jours du dépôt de code, et est répliqué au moins une fois sur [Pinata](https://pinata.cloud/).

## Informations IPFS actuelles
```
CID v0: QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
CID v1: bafybeihag3vxeicetgsgrlyqpacvwuvtlqhe4rums7fgcnmxko73qbtcwe
Passerelles:
https://bafybeihag3vxeicetgsgrlyqpacvwuvtlqhe4rums7fgcnmxko73qbtcwe.cf-ipfs.com/
https://gateway.ipfs.io/ipfs/QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
https://gateway.pinata.cloud/ipfs/QmdRtc3qB5WbPcqCvaZ598X2thY3MteFPvXS2BcVZgmSFr
```

## (Bientôt) Sauvegarde de La Boîte à Dons
Lorsque le site est visité, un node IPFS tourne dans le navigateur et enregistre automatiquement les fichiers de métadonnées et le code du site, rendant le service plus résilient et le plus rapide à charger pour tout le monde.
Pour aider plus de gens à atteindre le site, il suffira de le laisser ouvert, ou d'héberger les fichiers sur votre propre noeud IPFS ("IPFS pin").