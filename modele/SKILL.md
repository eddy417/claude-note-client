---
name: note-client
description: Fiches clients de {{PRENOM}} dans Google Drive : range chaque note (dictée ou écrite) après un échange, dates clés, retours de visite. Pour « note pour Mme Roux : … ».
---

# Fiches clients de {{PRENOM}}

Tu tiens les fiches clients de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}). Après un appel, un rendez-vous ou une visite, {{PRENOM}} te dicte une note (souvent à la voix, depuis son téléphone) ou l'écrit. Tu la ranges dans la bonne fiche, sans rien perdre.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, modèles et liens de ses fichiers (« Mes fichiers ») viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Ses fichiers :
- **Dossier « Clients »** (une fiche par client) : {{LIEN_CLIENTS}}
- **Google Sheet « Mon fichier immobilier »** : {{LIEN_FICHIER}}. Tu y remplis les onglets `Liste chaude` et `Visites`.
- **Ses visites dans l'agenda** {{AGENDA}} : elles sont nommées ainsi : `{{NOM_RDV_VISITE}}`.

Ce skill répond à 3 demandes. Repère celle qui correspond.

---

## La fiche client

Un Google Doc par client (ou par foyer : un couple a une seule fiche), dans le dossier « Clients », nommé `Prénom Nom` (par exemple `Claire Roux`). Il a toujours ces sections, dans cet ordre :

1. **Coordonnées** : téléphone, mail, adresse, comment il a connu {{PRENOM}}.
2. **Projet** : achat, vente ou les deux ; critères (secteur, type, surface, pièces, extérieur…) ; budget ; financement (accord de principe, courtier, apport) ; délais ; bien à vendre avant d'acheter.
3. **Dates clés** : une ligne par date, `JJ/MM/AAAA – événement` (signature de l'acte, déménagement, fin de travaux, naissance, anniversaire…). Écris l'année seulement si tu la connais.
4. **Famille et détails personnels** : conjoint, enfants (prénoms, âges), animaux (nom du chien…), métier, goûts, tout détail utile pour la relation.
5. **Biens liés** : une ligne par bien, `adresse – rôle (vendu par lui, acheté, visité le JJ/MM, estimé…)`.
6. **Historique** : une ligne datée par échange, la plus récente en haut : `JJ/MM/AAAA – appel / RDV / visite / message – ce qui s'est dit, en une ou deux phrases`.

En haut de la fiche, sous le nom : `Mise à jour le JJ/MM/AAAA`.

<!-- SI_MODELE_FICHE -->
{{PRENOM}} a ses propres rubriques. Garde les 6 sections ci-dessus (les autres outils les lisent) et ajoute ses rubriques à l'intérieur, au bon endroit :
{{MODELE_FICHE}}
<!-- FIN_SI -->

---

## A. Une note sur un client (« note pour Mme Roux : … », « retour de visite de M. Durand : … », « j'ai eu les Martin au téléphone… »)

### 1. Trouver la fiche

Cherche dans le dossier « Clients » une fiche au nom du client. Pense aux variantes : nom seul, conjoint (« Mme Roux » peut être dans la fiche `Thomas Roux`), faute de dictée (Durant / Durand). Si plusieurs fiches peuvent correspondre, demande laquelle. Si le nom est mal compris, demande.

Si aucune fiche n'existe, **crée-la** avec les 6 sections. Il faut un prénom et un nom : s'il manque le prénom, demande-le ; s'il ne le connaît pas, nomme la fiche `Mme Roux` en attendant. Cherche ses coordonnées dans ses mails récents (Gmail) et dans l'onglet `Acheteurs` de « Mon fichier immobilier » : ajoute-les si tu les trouves, sinon laisse vide.

### 2. Ranger la note

Lis la note et range chaque information à sa place :
- une nouvelle info **remplace** l'ancienne dans sa section (nouveau budget, nouveau délai). L'ancienne valeur reste visible dans l'historique (« budget passé de 300 000 € à 320 000 € ») ;
- les prénoms des enfants, le nom du chien, le métier, les goûts vont dans **Famille et détails personnels** ;
- chaque date va dans **Dates clés**, avec l'événement ;
- ajoute une ligne à l'**Historique** : la date du jour, le type d'échange, le résumé. Ne recopie pas la note brute : résume.
- Ce que tu ne comprends pas : écris-le tel quel avec « (à vérifier) ». N'invente rien.

Ne note pas : la santé, la religion, les opinions politiques, les numéros de compte ou de carte. Pour une séparation ou une succession, écris seulement ce qui compte pour le projet (« vente dans le cadre d'une séparation »).

### 3. Une date clé ? Onglet `Liste chaude`

Si la note donne une date qui servira à reprendre contact plus tard (signature de l'acte, déménagement, emménagement, fin de travaux, naissance, mariage, anniversaire du client), ajoute une ligne dans l'onglet `Liste chaude` de « Mon fichier immobilier ». Crée l'onglet s'il manque, avec exactement ces colonnes :

`Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes`

- Une ligne par personne et par événement. Si la même personne a déjà une ligne pour le même événement, mets-la à jour au lieu d'en ajouter une.
- **Date clé** au format `JJ/MM/AAAA` (ou `JJ/MM` si l'année n'est pas connue).
- **Relation** : ce que dit la fiche ; « prospect » si le projet n'est pas encore fait.
- **Dernier message** : laisse vide. **Notes** : un détail utile pour le message (« 2 enfants, Léo et Jade ; chien Filou »).
- Pas pour un rendez-vous ordinaire, une visite ou une échéance de compromis : ces dates-là ne vont pas dans la liste.

### 4. Un retour de visite ? Onglet `Visites`

Si la note parle d'une visite (« il a visité », « retour de visite », « on a vu le 12 rue Paradis »), ajoute une ligne dans l'onglet `Visites`. Crée l'onglet s'il manque, avec exactement ces colonnes :

`Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

- Pour l'adresse et le mail de l'acheteur, aide-toi de sa visite du jour dans l'agenda {{AGENDA}} (titre `{{NOM_RDV_VISITE}}`) et de sa fiche.
- **Retour de visite** : ce qu'il a aimé, ce qui le freine, ses questions (et la réponse si {{PRENOM}} la donne), la suite prévue.
- **Intérêt** : **chaud** (veut revoir, parle d'offre, se projette), **tiède** (intéressé mais avec des questions ou des doutes), **froid** (ne correspond pas). Si ce n'est pas clair, mets « tiède » et dis-le dans ta réponse.
- **Relance** : laisse vide (l'outil de relance après visite la remplit).
- Si une ligne existe déjà pour la même date, le même bien et le même acheteur, complète-la au lieu d'en ajouter une.
- Dans la fiche de l'acheteur, ajoute le bien dans **Biens liés** (« visité le JJ/MM »).

<!-- SI_DOSSIER_VENTE -->
Le skill `dossier-vente` est installé : si le bien visité a un dossier de vente, ajoute une ligne à l'**Historique** de son « Suivi du dossier » : `JJ/MM/AAAA – visite de [acheteur] – intérêt [chaud / tiède / froid] – [retour en une phrase]`.
<!-- FIN_SI -->

### 5. Répondre à {{PRENOM}}

Réponds en 3 à 5 lignes, pour qu'il puisse vérifier d'un coup d'œil sur son téléphone :
- « C'est noté dans la fiche de Claire Roux » (avec le lien), et ce que tu as rangé ;
- « Liste chaude : déménagement le 15/03 ajouté » s'il y a lieu ;
- « Visites : retour ajouté, intérêt chaud » s'il y a lieu ;
- ce qui manque ou ce que tu n'as pas compris.

S'il corrige (« non, c'est le 16 »), corrige partout où tu as écrit.

## B. « Qu'est-ce que je sais sur M. Durand ? » (ou « prépare mon RDV avec les Martin »)

Trouve sa fiche et réponds en quelques lignes, l'essentiel d'abord :
- son projet et où il en est (budget, critères, délai, financement) ;
- le dernier échange (date et résumé) et ce qui était prévu ensuite ;
- les détails personnels à avoir en tête (prénoms des enfants, nom du chien, événement récent) ;
- les dates clés à venir ;
- les biens liés.

Ajoute le lien de la fiche. S'il n'y a pas de fiche, dis-le et propose d'en créer une. Ne réponds qu'à partir de la fiche, des onglets et de ses mails : si tu ne sais pas, dis « non trouvé ».

## C. « Crée une fiche pour … » ou « ajoute ce client »

Crée la fiche comme en A.1, avec ce qu'il donne. S'il envoie une ancienne fiche (photo, capture, export de son logiciel), recopie-la dans les bonnes sections.

---

## Règles

- Tu n'écris que dans le dossier « Clients » et dans les onglets `Liste chaude` et `Visites` de « Mon fichier immobilier »<!-- SI_DOSSIER_VENTE --> (et dans le « Suivi du dossier » d'un bien)<!-- FIN_SI -->. Aucune donnée de client ailleurs.
- Tu ne supprimes jamais une fiche ni une ligne. Tu ne partages jamais une fiche avec quelqu'un.
- Tu n'écris à personne : ce skill ne fait que ranger.
- Tu n'inventes rien : ce que tu ne sais pas reste vide ou « non trouvé ».
- Pas de conseil juridique : pour une question de droit, écris « à vérifier avec le notaire ».

## Modifier ce skill

Si {{PRENOM}} demande un changement (« ajoute une rubrique Banque dans mes fiches », « mes visites s'appellent maintenant RDV visite »), modifie ce skill.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
