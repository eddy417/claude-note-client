# Installation de la Note client

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Note client depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `note-client`, enregistré dans son Claude. Après un échange avec un client, il dicte une note (à la voix sur son téléphone, ou par écrit) ; Claude la range dans la fiche du client, dans Google Drive : coordonnées, projet, budget, dates clés, prénoms des enfants, nom du chien, historique des échanges. Il crée la fiche si elle n'existe pas. Il demande aussi « qu'est-ce que je sais sur M. Durand ? » avant un rendez-vous ;
2. un dossier « Clients » dans son Google Drive, une fiche (Google Doc) par client ;
3. les onglets `Liste chaude` et `Visites` dans son Google Sheet « Mon fichier immobilier », remplis au fil des notes (dates clés, retours de visite). Les outils Liste chaude et Relance après visite s'en servent ;
4. une première note rangée tout de suite, pour tester.

Il n'y a pas de tâche planifiée : l'outil marche quand il lui parle.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-note-client/main/modele/SKILL.md
- Exemple de note et de fiche : https://raw.githubusercontent.com/eddy417/claude-note-client/main/modele/exemple-fiche.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, horaires, modèles, liens de « Mes fichiers »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre identité et le lien de votre fichier immobilier. » Si une réponse donnée pendant l'installation servira à d'autres outils (lien du dossier « Clients », lien de « Mon fichier immobilier », modèle de fiche), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, demande aussi son prénom, son nom, son réseau et son adresse mail.

Regarde aussi si le skill `dossier-vente` est installé : si oui, les retours de visite seront aussi notés dans le « Suivi du dossier » du bien.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis on range ensemble une vraie note sur un de vos clients. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Google Drive** (créer et remplir les fiches clients, et le Google Sheet « Mon fichier immobilier ») ;
- **Google Agenda** (retrouver la visite du jour quand il dicte un retour de visite) ;
- **Gmail** (retrouver le mail ou le téléphone d'un nouveau client).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ses fiches actuelles.** « Avez-vous déjà des fiches clients, quelque part : dans Google Drive, dans votre logiciel ou CRM, dans un carnet, un fichier Excel ? Envoyez-m'en une ou deux ici (photo, capture d'écran, PDF ou lien) : je m'en sers comme modèle. » C'est la question la plus importante. S'il en envoie, relève ses rubriques et montre-lui comment elles se rangent dans les 6 sections de la fiche (Coordonnées · Projet · Dates clés · Famille et détails personnels · Biens liés · Historique). Ses rubriques en plus sont gardées. S'il n'a rien, montre-lui la fiche de l'exemple (adresse plus haut) et demande si elle lui convient. Ne recopie pas toutes ses anciennes fiches : il pourra en ajouter une à la fois (« crée une fiche pour… »).
2. **Le dossier « Clients ».** Regarde d'abord dans son profil (« Mes fichiers »), puis dans son Drive, s'il a un dossier « Clients ». Sinon : « Je crée un dossier "Clients" à la racine de votre Google Drive, avec une fiche par client. D'accord ? » (oui) S'il range déjà ses clients dans un autre dossier Drive, demande son lien et utilise-le.
3. **« Mon fichier immobilier ».** Regarde d'abord dans son profil (« Mes fichiers »), puis dans son Drive, s'il a un Google Sheet « Mon fichier immobilier ». Sinon : « Je crée un fichier "Mon fichier immobilier" dans votre Google Drive, avec un onglet "Liste chaude" (les dates pour reprendre contact) et un onglet "Visites" (vos retours de visite). Vos autres outils Claude s'en serviront aussi. D'accord ? » (oui)
4. **Ses rendez-vous de visite.** Regarde dans son Google Agenda les rendez-vous des 30 derniers jours qui ressemblent à des visites, et propose ce que tu as vu : « Vos visites sont dans l'agenda "[nom]" et s'appellent par exemple "Visite – 12 rue Paradis – M. Roux". C'est bien ça ? » Si tu ne trouves rien, demande : « Comment appelez-vous vos rendez-vous de visite dans votre agenda ? » (« Visite – [adresse] – [acheteur] »)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Crée ce qui manque dans son Drive :
   - le dossier « Clients » à la racine, s'il a dit oui à la question 2 ;
   - le Google Sheet « Mon fichier immobilier » à la racine, s'il n'existe pas ;
   - dans ce fichier, les onglets qui manquent, avec exactement ces colonnes :
     - `Liste chaude` : `Prénom et nom | Mail | Téléphone | Relation (ancien vendeur / ancien acheteur / prospect / partenaire) | Date clé | Événement | Dernier message | Notes`
     - `Visites` : `Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

   Ne touche pas aux autres onglets. Si tu ne peux pas créer un fichier, dis-le-lui et demande-lui de le créer vide avec le bon nom, puis de te coller son lien.
2. Lis le modèle `modele/SKILL.md` (adresse plus haut).
3. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_CLIENTS}}` : le lien du dossier « Clients » ;
   - `{{LIEN_FICHIER}}` : le lien de « Mon fichier immobilier » ;
   - `{{AGENDA}}` : le nom de l'agenda de ses visites ;
   - `{{NOM_RDV_VISITE}}` : la façon dont il nomme ses visites, avec des crochets pour ce qui change (par exemple `Visite – [adresse] – [acheteur]`) ;
   - `{{MODELE_FICHE}}` : ses rubriques en plus, une par ligne, avec la section où chacune va (par exemple « Source du contact → Coordonnées »).

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_MODELE_FICHE` s'il a des rubriques en plus, `SI_DOSSIER_VENTE` (il y en a deux) si le skill `dossier-vente` est installé. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
4. Crée le dossier `note-client/` avec ce `SKILL.md` à l'intérieur. S'il t'a envoyé une fiche modèle en fichier, copie-la dans `note-client/modeles/` en remplaçant les noms et coordonnées du client par des crochets.
5. Fais-en une archive `note-client.zip` dont le dossier `note-client/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
6. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
7. Attends qu'il te confirme que c'est fait.

## Étape 4 : tester sur une vraie note

Demande-lui : « Pensez à un client avec qui vous avez échangé récemment. Dites-moi ce que vous savez de lui, comme vous le diriez à un collègue : "note pour Mme Roux : …". Si vous voulez, dictez-la avec le micro. » Suis les instructions de son skill (partie A).

Montre-lui la fiche créée (le lien) et les lignes ajoutées dans « Mon fichier immobilier ». Puis demande-lui d'écrire « qu'est-ce que je sais sur [ce client] ? » pour voir la réponse (partie B).

Dis-lui qu'il peut faire la même chose depuis **l'app Claude sur son téléphone**, dans une nouvelle conversation, en appuyant sur le micro : son skill y est aussi.

Demande-lui ce qu'il veut changer. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : tâche planifiée

Aucune : cet outil marche seulement quand il lui parle. Passe à l'étape 6.

## Étape 6 : conclure

Termine par un message court, avec les phrases à retenir :
- après un appel, un rendez-vous ou une visite : « note pour Mme Roux : … » (à la voix sur le téléphone, c'est le plus rapide) ;
- avant un rendez-vous : « qu'est-ce que je sais sur M. Durand ? » ;
- pour un nouveau client : « crée une fiche pour Paul Martin, 06… » ;
- les dates clés vont dans sa Liste chaude et les retours de visite dans l'onglet Visites : les outils **Liste chaude** (https://github.com/eddy417/claude-liste-chaude) et **Relance après visite** (https://github.com/eddy417/claude-relance-visites) s'en servent ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « note-client », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« ajoute une rubrique Banque »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer.

Si le lien du dossier « Clients » ou de « Mon fichier immobilier » n'est pas encore dans son profil, propose-lui de l'y ajouter.

## Règles

- Tu ne supprimes jamais une fiche ni une ligne. Tu ne partages jamais un fichier avec quelqu'un.
- Tu n'écris à personne pendant l'installation.
- Ne recopie aucune donnée des clients en dehors du dossier « Clients » et des onglets `Liste chaude` et `Visites`.
- Tu n'inventes rien : ce que tu ne sais pas reste vide.
- Si une étape échoue (connecteur, création d'un fichier), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
