# À propos d'Ethereum
Ethereum est un protocole de blockchain globale distribuée et décentralisée publique.

Un réseau Ethereum est composé d'ordinateurs (noeuds) exécutant le même registre d'instructions en même temps. Il agit ainsi comme un "Ordinateur Universel" capable de traiter des contrats intelligents ("smart contracts") sans risque de triche, altération ou destruction.
Le consensus entre les noeuds est atteint grâce à des mathématiques complexes et de la cryptographie avancée garantie l'immuabilité de la chaîne. Les transactions sont traités un bloc après l'autré, miné toutes les 13 secondes environ (au moment de la rédaction de cette page) par les noeuds. Les mineurs sont ensuite récompensés par la distribution des frais de transactions. La monnaie du système utilisée pour ces frais est appelée l'Ether.

Ethereum est la plateforme blockchain la plus avancée et utilisable au monde. Elle permet le développement d'applications décentralisées sans nécessité de tiers de confiance comme, par exemple, des places de marché ou des services à la demande.

[En savoir plus sur les blockchains et Ethereum](https://ethereum.org/)

## Pourquoi une Blockchain ?
Ethereum apporte de par son design plusieurs propriétés essentielles à une plateforme de dons.

La _décentralisation_ de la plateforme permet que la puissance de calcul nécessaire à protéger le registre global contre toute altération, soit suffisamment partagée pour qu'aucun acteur (individu ou organisation) ne puisse prendre le contrôle de l'historique de la chaîne. Plus une blockchain est décentralisée, plus elle est sécurisée. Ethereum étant publique, n'importe qui peut contribuer à sa sécurité.

L'_immuabilité_ signifique que les transactions qui ont été enregistrées ne peuvent pas être annulées ou modifiées, garantissant le transfert de valeur et sécurisant les votes ou autres instructions.
Lorsque le code source d'un contrat intelligent est ouvert, tout le monde peut vérifier que l'application utilise effectivement la bonne version du code et que ses instructions sont sûres et fiables. Grâce à cela, il n'y a aucun besoin de tiers de confiance lors d'une transaction, tant que vous ayez confiance en la blockchain et le contrat.
Le reçu d'une transaction valide sur la blockchain ne peut pas être altéré.

La _transparence_ de la plateforme signifie que chaque transaction peut être vérifiée librement et gratuitement par quiconque navigue dans le registre, avec l'éventuelle valeur transférée et les données des instructions exécutées. Les données encryptées n'apparaissent jamais déchiffrées sur la chaîne.
Lors d'un don, vous envoyez une somme d'Ether vers le contract intelligent de l'application. Vous pouvez naviguer le registre et retrouver le reçu votre transaction dans lequel apparaît la preuve de la redistribution de cette somme vers les portefeuilles Ethereum des destinataires enregistrés. Vous pouvez donc continuer à tracer les fonds jusqu'à atteindre le portefeuille d'un projet ou d'un contributeur. Vous pouvez donc contrôler que les dons circulent correctement et ne sont pas détournés.

La _haute fréquence de production des blocs_ signifie que les transactions se produisent quasiment en temps-réel, permettant ainsi d'obtenir des applications plus fluides, bloquées uniquement pendant les quelques secondes lors desquelles les enregistrements sont cumulés au sein d'un bloc et ce bloc ajouté à la chaîne.
La confirmation de la distribution de vos dons vers une multitude de destinataires ne prend que quelques secondes.

Son _universalité_ signifie que la plateforme Ethereum et les contrats déployés sur celle-ci sont accessibles par toute application connectée à Internet, quelque soit l'appareil, le langage de programmation, sans possibilité de censure ou contrôle des communications. À son niveau le plus basique, il suffit d'écrire 10 mots sur un morceau de papier pour disposer d'un portefeuille sur la blockchain Ethereum.

## Contrat intelligent LaBoîteÀDons
Le contract vérifie la distribution par rapport à la liste des campagnes nominées par la communauté ([plus de détails dans la section Gouvernance](./Gouvernance-Organigr.am-(français))).
Puis, si tout est en ordre, il transfert les parts une par une. Le contrat ne garde aucun solde lui-même.
En cas d'échec, les fonds sont retournés vers le portefeuille du donateur.

