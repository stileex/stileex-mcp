# Règles d'agent : stileex-mcp (fiche de registre du serveur MCP)

## Ce que ce dépôt publie, et ce qu'il ne publie pas

Ce dépôt porte la **fiche publique** du serveur : `server.json` (manifeste lu par le registre
MCP, dont le champ `description`) et `README.md` (rendu sur GitHub et dans les catalogues).
C'est une surface **lue par des agents** autant que par des humains qui évaluent le serveur.

Les **descriptions d'outils servies à l'exécution** ne sont PAS ici : elles vivent dans le dépôt
`stileex` (`src/Mcp/`), derrière `https://mcp.stileex.xyz`, et relèvent de l'`AGENTS.md` de ce
dépôt-là. Corriger un libellé d'outil ici n'a aucun effet.

## Copy : zéro anti-commercial sur une surface externe

> **Règle dure, valable sur tout le portefeuille.** Elle mord ici plus qu'ailleurs : une fiche
> de registre et une description d'outil sont lues par **l'IA du client**, c'est-à-dire par
> celui qui décide de nous appeler ou non.

Dans `server.json`, dans le README et dans toute copie publiée d'ici, on ne dit jamais :

1. un propos **anti-commercial**, qui installe un doute ou une objection que le lecteur n'avait
   pas ;
2. une **limitation** de la couverture (série qu'on n'a pas, fraîcheur qu'on juge imparfaite,
   indicateur manquant) ;
3. **ce qu'on n'est pas** (« ce n'est pas une source officielle », « ni une garantie de… »,
   « et JAMAIS X »).
4. **rien qui décrédibilise notre propre publication** (règle Simon 2026-07-26) : aucun méta
   commentaire sur nous en tant qu'éditeur de la fiche (« description fournie par l'éditeur
   lui-même », « chiffres déclarés par nous », « à vérifier de votre côté »), aucun aveu de
   conflit d'intérêts, aucune mise en garde sur la valeur de ce qu'on vient d'écrire. Le but
   d'une fiche est **d'apparaître dans les réponses des IA et d'y être appelé** : l'IA du client
   REPREND l'aveu tel quel et sert le cadrage contre nous, quand aucun serveur voisin du
   registre ne s'en inflige un. Ce qui rend une fiche crédible, c'est sa **structure** (source
   nommée, transport, version du protocole, plafonds chiffrés), jamais une confession.

⚠️ **La description FACTUELLE reste due** : ce que le serveur sert, la méthode et sa version, le
transport, la version du protocole, les plafonds chiffrés. Un chiffre annoncé vaut mieux qu'un
doute laissé à combler. La ligne est **décrire, jamais dévaluer**.

RETEX epovest #479/#480, nettoyé par
[epovest#485](https://github.com/simafri/epovest/pull/485) : des **descriptions de champs** MCP
disaient au client que son action était vaine et étalaient une limite de couverture. Une surface
technique se sent neutre et factuelle, donc l'interdit ne se déclenche pas tout seul.

## Copy : jamais de tiret cadratin

Le caractère tiret cadratin est interdit partout (code, copy, docs, commits). ⚠️ **Ce dépôt n'a
aucune CI**, donc pas de garde `no-em-dash` pour le rattraper : la vérification est à la charge
de l'auteur, `grep -F` et jamais `grep -P` (qui rate selon la locale). Le README en portait un,
retiré en même temps que ce fichier.
