# Registre de veille de sites

**Un journal de veille de sites web pour les petites équipes, local d’abord, sans compte et sans abonnement : rapports écrits en français, anglais et espagnol, interface en 76 langues. Nous consignons chaque vérification à la main, et le registre garde la preuve datée.**

**Outil en ligne :** https://oviainc.github.io/site-watch-ledger/

![Flux de travail : consigner une vérification, journal de preuve daté, rapport hebdomadaire](assets/workflow.svg)

![Aperçu de l’outil : tableau de bord avec un nombre de jours avant expiration du certificat et des lignes de journal](assets/preview.svg)

## Ce que nous avons construit

Nous avons construit ce registre pour un travail simple qui compte chaque semaine : savoir quels sites ont été vérifiés, quand chaque vérification a eu lieu, ce qu’elle a révélé, et quel certificat arrive bientôt à expiration. La mémoire et les notes éparses ne peuvent pas répondre à ces questions plus tard. Un journal daté le peut.

Dit clairement : la version 1 est un journal manuel. L’outil ne récupère rien, ne teste rien et ne surveille rien par lui-même. Nous visitons chaque site, nous consignons ce que nous trouvons, et le registre garde le tout en ordre.

Avec cet outil, nous :

- Ouvrir sur une **entreprise fictive de démonstration**, Verano Studio, dont les trois sites de démonstration portent des vérifications déjà consignées en anglais, en français et en espagnol sous une bannière clairement indiquée, pour que le journal de preuve daté, le compte à rebours des certificats et le rapport hebdomadaire aient déjà de quoi travailler ; un clic efface la démonstration définitivement et repart de zéro
- Ajoutons un **site** une fois, avec un nom, une adresse et une **date d’expiration du certificat** relevée sur le certificat lui-même
- Nommons un **responsable du renouvellement** pour chaque site, la personne qui renouvelle son certificat : le nom figure dans le tableau des sites à côté de la date d’expiration, se définit ou s’efface depuis la liste à tout moment, est compté au tableau de bord, est réparti dans une vue **Par responsable du renouvellement**, et passe dans le rapport hebdomadaire, qui nomme aussi les sites sans responsable au registre, pour qu’un certificat qui expire pointe toujours vers une personne, jamais seulement vers une date
- Relisons la veille **par dernière vérification** : chaque site regroupé selon sa dernière vérification, vérifié dans les 7 derniers jours, dernière vérification il y a 8 à 30 jours, ou il y a plus de 30 jours ou jamais vérifié, avec un nombre et une part pour chaque groupe, pour qu’un site qui sort du rythme hebdomadaire soit un nombre d’un coup d’œil, pas un manque découvert plus tard
- Relisons la veille **par expiration du certificat** : chaque site regroupé selon la date d’expiration à son registre, expiré, échéance sous 30 jours, échéance à plus de 30 jours, ou aucune date d’expiration fixée, avec un nombre et une part pour chaque groupe, pour que la fenêtre de renouvellement soit une image de tout le registre, pas un signal lu site par site
- Relisons la veille **par dernier statut** : chaque site regroupé selon le statut de sa vérification la plus récente, en ligne, hors ligne, modifié ou problème, ou aucune vérification encore, avec un nombre et une part pour chaque groupe, pour que les sites qui demandent attention d’abord soient une image de tout le registre, pas un balayage du tableau
- Relisons la veille **par site** : chaque site avec les vérifications consignées pour lui, sa part de toutes les vérifications, et la date et le statut de sa dernière vérification, le plus vérifié d’abord, pour que les sites qui portent le rythme de vérification, et les sites sans aucune vérification, soient une image de tout le registre, pas un comptage du journal
- Consignons une **vérification** pour un site en quelques secondes : la date, un statut choisi parmi en ligne, hors ligne, modifié ou problème, et une note, les notes de changement vivant dans ce champ de note
- Voyons un **tableau de bord** pour chaque site : les jours restants avant l’expiration du certificat, un signal expiré une fois la date passée, un signal expire bientôt à partir de 30 jours, et le dernier statut consigné avec sa date
- Gardons un **journal de preuve daté** : chaque vérification consignée, de la plus récente à la plus ancienne, chacune liée à son site, sa date, son statut et sa note
- Construisons un **rapport hebdomadaire** à partir du seul registre : sites suivis, vérifications consignées dans les 7 derniers jours avec leurs statuts, expirations de certificat sous 30 jours nommées avec leurs dates et leur responsable du renouvellement quand il est au registre, sites sans vérification dans les 7 derniers jours nommés, et sites sans responsable du renouvellement nommé, pour que les manques se voient au lieu de s’oublier
- Rédigeons ce rapport en **français, en anglais ou en espagnol**, dans la langue choisie sur la barre de langue
- Exportons ou importons une **sauvegarde JSON** de l’ensemble, pour que tout le registre passe d’un appareil à l’autre et reste récupérable

## Pour qui nous l’avons construit

Les petites équipes, les studios, les travailleurs indépendants et les propriétaires de sites qui veillent sur un site web ou plusieurs, et qui veulent une réponse claire, sur papier, à ce qui a été vérifié cette semaine et à ce qui demande attention ensuite. Le registre convient à toute personne qui vérifie des sites à la main aujourd’hui et qui en a assez de prouver ces vérifications de mémoire, depuis des fils de discussion ou des notes volantes.

## Les langues, correctement

L’interface porte l’ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l’anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. Le rapport hebdomadaire reste rédigé en **français, en anglais ou en espagnol**, dans la langue rédigée à la main choisie pour lui, pas seulement les boutons et les titres. L’interface et le texte du rapport, dans chacune de ces trois langues, sont écrits dans cette langue, sans passer par une traduction mot à mot automatique.

## Comment l’avantage se construit

- **Vos données s’accumulent ici.** Chaque site ajouté et chaque vérification consignée rendent le rapport hebdomadaire suivant plus solide. Un historique daté de vérifications est un registre qu’un carnet vierge ne peut pas égaler, car l’historique lui-même est la preuve.
- **La profondeur linguistique est le créneau.** Les journaux de veille et les outils de statut traitent souvent les autres langues comme un ajout tardif. Nous avons écrit tout le flux et le rapport, en français, en anglais et en espagnol dès le départ, et l’interface porte 76 langues.
- **Le compte à rebours des certificats s’accumule aussi.** Chaque site porte sa propre date d’expiration, donc la pression du renouvellement se lit dans le registre lui-même, des semaines à l’avance, au lieu d’arriver par surprise le jour où un certificat tombe.
- **Le responsable fait partie du registre aussi.** Une date sans nom attaché est une alerte que personne ne détient. Le responsable du renouvellement siège dans le même registre que la date d’expiration, donc le compte à rebours pointe vers une personne, et les sites qui en manquent encore restent visibles dans la vue et le rapport jusqu’à ce que chaque certificat ait un nom.
- **L’ancienneté fait partie du registre aussi.** Un site que personne n’a regardé depuis un mois est un manque que le registre doit nommer lui-même. La vue Par dernière vérification regroupe chaque site selon l’âge de sa dernière vérification, pour que le rythme hebdomadaire lise ses propres manques avant qu’ils deviennent un certificat expiré ou une page cassée.
- **L’expiration se relit, elle ne se retient pas.** Une date de certificat assise dans un tableau se survole facilement. La vue Par expiration du certificat regroupe chaque site selon la proximité de sa date, expiré, échéance dans la fenêtre de renouvellement de 30 jours, échéance plus tard, ou sans aucune date, pour que ce qui doit se renouveler d’abord se lise dans le registre d’un coup d’œil.
- **Le statut se relit, il ne se cherche pas.** Un signal hors ligne ou problème assis dans une ligne de tableau se manque facilement quand le registre grandit. La vue Par dernier statut regroupe chaque site selon ce que sa dernière vérification a trouvé, pour que ce qui doit se corriger d’abord se lise dans le registre d’un coup d’œil, et un site sans aucune vérification se tient dans son propre groupe au lieu de sembler en ordre.
- **La couverture se relit, elle ne se suppose pas.** Un total de vérifications ne dit rien de l’endroit où les vérifications sont tombées. La vue Vérifications par site relit chaque vérification vers le site auquel elle appartient, pour qu’un site vérifié chaque semaine et un site jamais vérifié se tiennent côte à côte dans le registre, et que le rythme hebdomadaire se juge site par site, pas par son total.
- **Les manques s’accumulent aussi.** Le rapport hebdomadaire nomme les sites sans vérification dans les 7 derniers jours. Une routine qui nomme ses propres manques devient plus difficile à abandonner, semaine après semaine.
- **L’outil s’ancre dans le rythme hebdomadaire.** Vérifier des sites et rendre compte de ces vérifications ne sont pas des tâches ponctuelles ; ce sont un rythme. Un outil placé dans ce rythme reste.
- **Les clients le voient.** Un rapport hebdomadaire construit à partir d’un journal daté se lit autrement qu’une assurance verbale. La preuve circule, et l’outil se découvre à travers les rapports eux-mêmes.

## Local d’abord et privé

Il n’y a ni compte ni serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l’appareil où l’outil est utilisé. Rien n’est envoyé nulle part. L’outil n’adresse aucune demande aux sites de la liste : consigner une vérification ne contacte jamais le site nommé. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

## Utilisation

Ouvrez l’outil, ajoutez chaque site une fois avec sa date d’expiration de certificat et le nom de la personne qui le renouvelle, consignez une vérification chaque fois qu’un site est regardé, et construisez le rapport hebdomadaire en fin de semaine. Aucune étape d’inscription ne se met en travers.

## La version gérée : Prove It on Paper

Le Registre de veille de sites est la porte d’entrée gratuite de **Prove It on Paper**, le système OVIA pour les registres qui tiennent lieu de preuve : journaux datés, rapports clairs et preuves gardées en ordre. Dans l’outil gratuit, les vérifications restent entre nos mains, à dessein. Dans la version gérée, la veille elle-même est faite pour le client : vérifications menées selon un rythme fixé, résultats consignés dans le même type de journal daté, dates de certificat suivies avant leur expiration, et rapport hebdomadaire livré à partir du registre. L’outil gratuit reste gratuit dans tous les cas ; la version gérée est là lorsque la routine mérite d’être confiée, et le registre construit ici montre exactement à quoi cette routine ressemble.

## Licence

MIT, voir `LICENSE`.
