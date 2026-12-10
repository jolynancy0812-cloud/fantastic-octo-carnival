# Cours : Utiliser l'IA au quotidien dans les métiers administratifs, de centre d'appels et d'accueil

**Public visé :** agents administratifs, téléconseillers, agents d'accueil
**Niveau :** débutant à intermédiaire
**Durée estimée :** 6 h (3 modules de 2 h)
**Objectif général :** savoir utiliser un assistant IA (type ChatGPT, Mistral, Copilot…) de manière efficace, sûre et professionnelle dans son travail quotidien.

## Objectifs pédagogiques

À la fin de ce cours, l'apprenant sera capable de :

1. Rédiger des prompts efficaces en suivant la procédure en 4 étapes : **Rôle, Contexte, Tâche, Format**.
2. Utiliser l'IA pour rédiger, reformuler, résumer et corriger des textes professionnels.
3. Préparer et dérouler des appels clients avec l'aide de l'IA.
4. Automatiser les tâches répétitives (modèles de courriers, comptes rendus, FAQ).
5. Identifier les limites de l'IA et appliquer les règles de confidentialité et de vérification.

---

## Module 0 — Les bases (45 min)

### 0.1 Qu'est-ce qu'un assistant IA ?

Un assistant IA générative produit du **texte** à partir d'une consigne (le **prompt**). Ce n'est ni un moteur de recherche, ni une base de données : il **génère** des réponses, qui peuvent contenir des erreurs (on appelle cela des « hallucinations »).

**À retenir :**

- L'IA est un **assistant**, pas un décideur. Vous restez responsable de ce que vous envoyez.
- L'IA ne connaît pas vos dossiers internes, sauf si vous lui fournissez les informations.
- Ne jamais saisir de données personnelles ou confidentielles (noms de clients réels, numéros de sécurité sociale, IBAN, mots de passe) dans un outil IA non autorisé par votre organisation.

### 0.2 La procédure de rédaction d'un prompt en 4 étapes : R.C.T.F.

Toujours rédiger son prompt dans cet ordre :

| Étape | Élément | Ce qu'on fait | Exemple |
| 1 | **Rôle** | Dire à l'IA qui elle doit être | « Tu es agent d'accueil. » |
| 2 | **Contexte** | Préciser la situation et le ton | « Un visiteur attend depuis 30 minutes sans rendez-vous. Ton : courtois et rassurant. » |
| 3 | **Tâche** | Dire à l'IA quoi faire exactement | « Rédige un message pour l'annoncer au visiteur et lui proposer une alternative. » |
| 4 | **Format** | Indiquer la forme et la longueur | « Un texte de 3 phrases maximum, prêt à dire à voix haute. » (forme : e-mail, liste, tableau, texte oral…) |

**Exemple faible :** « Écris un courrier. » — aucune des 4 étapes n'est présente.

**Exemple fort (les 4 étapes dans l'ordre) :**

> **1. Rôle :** Tu es agent administratif dans le service petite enfance d'une mairie.
> **2. Contexte :** Un citoyen a demandé l'inscription de son enfant à la crèche ; sa demande est refusée faute de places. Le ton doit être empathique mais formel.
> **3. Tâche :** Rédige le courrier de réponse qui annonce le refus, explique la raison et propose un rendez-vous pour étudier les alternatives.
> **4. Format :** Un courrier de 150 mots maximum, avec objet, formule d'appel et formule de politesse.

### 0.3 Les 5 usages clés pour ces métiers

1. **Rédiger** : courriers, e-mails, réponses types.
2. **Reformuler** : simplifier, professionnaliser, adapter le ton.
3. **Résumer** : condenser un dossier, une réclamation, une réunion.
4. **Structurer** : tris, check-lists, procédures, FAQ.
5. **Simuler** : jouer le rôle d'un client difficile pour s'entraîner.

### 0.4 Exercice d'échauffement — Module 0 (15 min)

**Exercice 0.1 — Reconstruire le prompt**

Le prompt suivant est trop vague : « Fais un résumé de cette réclamation. »

Réécrivez-le en suivant les 4 étapes R.C.T.F. : rôle (assistant du service client), contexte (une réclamation d'un client mécontent à traiter ce matin ; ton neutre et factuel), tâche (résumer le problème, la demande du client et l'urgence), format (3 puces courtes).

### Corrigé — Module 0

**Corrigé 0.1 (exemple de bonne réponse, étape par étape) :**

> **1. Rôle :** Tu es l'assistant du service client d'une entreprise.
> **2. Contexte :** Je dois traiter ce matin une réclamation d'un client mécontent. Le ton de mon analyse doit être neutre et factuel.
> **3. Tâche :** À partir du texte que je te donne, résume le problème, la demande exacte du client et le niveau d'urgence.
> **4. Format :** Une liste de 3 puces courtes.

**Critères d'évaluation :** les 4 étapes présentes, dans l'ordre ; le contexte contient bien la situation ET le ton ; le format précise la forme (liste) et la longueur (3 puces courtes).

---

## Module 1 — L'IA pour l'agent administratif (2 h)

### 1.1 Cas d'usage principaux

| Tâche | Apport de l'IA | Vigilance |
| Rédiger un courrier / e-mail | Gain de temps, ton maîtrisé | Vérifier les noms, dates, références |
| Reformuler en langage clair | Compréhension par l'usager | Ne pas dénaturer le contenu juridique |
| Résumer un long dossier | Lecture rapide avant traitement | Contrôler que rien d'essentiel ne manque |
| Créer des réponses types | Bibliothèque réutilisable | Faire valider par le responsable |
| Préparer un compte rendu de réunion | Structuration automatique | Anonymiser les intervenants si besoin |
| Classer / trier (catégoriser des demandes) | Cohérence du classement | Recouper avec la nomenclature officielle |

### 1.2 Démonstration guidée (à faire en direct)

**Scénario :** vous recevez une réclamation confuse de 3 paragraphes. Rédigez le prompt avec la classe en suivant les 4 étapes :

> **1. Rôle :** Tu es un assistant du service administratif.
> **2. Contexte :** Je viens de recevoir une réclamation de 3 paragraphes, rédigée de façon confuse, que je dois traiter aujourd'hui. Ton attendu : d'abord neutre pour l'analyse, puis courtois pour la réponse.
> **3. Tâche :** Résume d'abord cette réclamation en 3 points (le problème, ce que le client demande, le degré d'urgence perçu). Ensuite, propose un projet de réponse.
> **4. Format :** L'analyse en 3 puces ; la réponse en 120 mots maximum.

**Point pédagogique :** la tâche (étape 3) demande *d'abord* l'analyse, *ensuite* la rédaction. On obtient un travail en deux étapes, plus fiable. Le ton (étape 2) est annoncé dès le contexte.

### 1.3 Exercices — Module 1

**Exercice 1.1 — Le prompt raté (15 min)**

Voici un prompt trop vague : « Écris une lettre pour un retard de livraison. »

Réécrivez-le en appliquant les 4 étapes R.C.T.F. :

- **Rôle :** assistant du service client d'un e-commerçant.
- **Contexte :** client M. Martin mécontent, commande n° 45231 livrée avec 8 jours de retard ; ton apologétique mais professionnel, sans excès.
- **Tâche :** rédiger l'e-mail qui s'excuse, annonce un nouvel envoi sous 48 h et propose un bon de réduction de 10 %.
- **Format :** un e-mail de 100 mots maximum, avec objet.

**Exercice 1.2 — Résumer un dossier (15 min)**

On vous donne ce texte (à copier dans l'IA) :

> « Monsieur Dupont a contacté le service à trois reprises ce mois-ci. Le 3, il signalait une erreur de prélèvement de 45,90 € suite à un double abonnement. Le 12, il indiquait que le remboursement promis sous 15 jours n'était pas arrivé. Le 25, il a exprimé son intention de saisir le médiateur si la situation n'était pas régularisée. Le dossier de remboursement a été validé le 20 mais bloqué en comptabilité pour vérification de RIB. Monsieur Dupont a également mentionné un problème de facturation sur les mois de janvier et février. »

Rédigez votre prompt en 4 étapes : **Rôle** (assistant du service consommateurs), **Contexte** (dossier client à reprendre avant traitement, réclamation en cours ; ton neutre et factuel), **Tâche** (résumer en 3 puces : faits, demandes du client, risques — puis classer le dossier par priorité en justifiant en une phrase), **Format** (3 puces + 1 phrase de priorité). Comparez le résultat avec votre propre lecture. Que manque-t-il éventuellement ?

**Exercice 1.3 — Créer une réponse type réutilisable (20 min)**

Rédigez le prompt en 4 étapes pour créer un modèle de réponse aux demandes de duplication d'acte de naissance (service état civil) :

- **Rôle :** assistant du service état civil d'une mairie.
- **Contexte :** réponses aux citoyens qui demandent la duplication d'un acte de naissance ; ton formel et courtois ; il faut prévoir 2 situations : dossier complet / pièces manquantes.
- **Tâche :** rédiger un modèle de réponse avec des **zones variables entre crochets** ([NOM], [DATE_DEMANDE], [PIÈCES_MANQUANTES], etc.) et les 2 variantes.
- **Format :** un courrier type avec objet, 2 variantes clairement séparées.

**Exercice 1.4 — Traduire le jargon (15 min)**

On vous donne cette phrase officielle : « Il ressort des éléments versés au dossier que la demande introduite par le requérant est susceptible d'être accueillie favorablement sous réserve de la production des justificatifs requis. »

Rédigez le prompt en 4 étapes : **Rôle** (assistant spécialisé en écriture simple), **Contexte** (phrase officielle destinée à un citoyen non-juriste ; ton accessible et respectueux), **Tâche** (reformuler sans perdre le sens), **Format** (2 phrases simples, vocabulaire de niveau collège).

**Exercice 1.5 — Mini-projet (25 min)**

Construisez votre **kit de démarrage IA** : 3 prompts prêts à l'emploi pour votre poste (un courrier, un résumé, une procédure/check-list), chacun rédigé en 4 étapes R.C.T.F. Testez-les, ajustez-les, notez la version finale sur une fiche.

### Corrigés — Module 1

**Corrigé 1.1 (exemple de bonne réponse, étape par étape) :**

> **1. Rôle :** Tu es un assistant du service client d'un e-commerçant.
> **2. Contexte :** Le client M. Martin est mécontent : sa commande n° 45231 a été livrée avec 8 jours de retard. Le ton doit être sincèrement apologétique mais professionnel, sans excès.
> **3. Tâche :** Rédige un e-mail qui présente nos excuses, annonce un nouvel envoi sous 48 h et propose un geste commercial : un bon de réduction de 10 %.
> **4. Format :** Un e-mail de 100 mots maximum, avec l'objet.

**Critères :** les 4 étapes présentes et dans l'ordre ; le ton figure dans le contexte ; la forme (e-mail) et la longueur (100 mots) dans le format.

**Corrigé 1.2 (réponse attendue, à titre indicatif) :**

- **Faits :** erreur de prélèvement de 45,90 € signalée le 3 ; remboursement validé le 20 mais bloqué en comptabilité (vérification de RIB) ; incident de facturation évoqué sur janvier–février.
- **Demandes du client :** remboursement effectif du trop-perçu et régularisation des factures.
- **Risques :** intention annoncée de saisir le médiateur → risque de réclamation formelle. **Priorité : élevée** (menace de médiation + dossier en attente + incident récurrent).
- *Ce qui peut manquer dans le résumé IA : le détail des mois de facturation concernés (janvier/février) et la date butoir des 15 jours annoncés au client — à toujours vérifier.*

**Corrigé 1.3 (exemple de réponse type obtenue) :**

> **Objet :** Votre demande d'acte de naissance — réponse
> Madame, Monsieur,
> Nous avons bien reçu votre demande de duplication d'acte de naissance enregistrée le [DATE_DEMANDE].
> **[Variante A — dossier complet]** Votre dossier est complet. L'acte vous sera adressé sous [DELAI] jours à l'adresse indiquée.
> **[Variante B — pièces manquantes]** Votre dossier est incomplet. Merci de nous transmettre : [PIÈCES_MANQUANTES]. Dès réception, l'acte sera délivré sous [DELAI] jours.
> Nous restons à votre disposition.
> [SIGNATURE]

**Critères :** zones variables claires, 2 variantes, ton formel, pas de données réelles.

**Corrigé 1.4 (exemple de reformulation) :**

« D'après les documents de votre dossier, votre demande a de bonnes chances d'être acceptée, à condition de nous envoyer les justificatifs demandés. »

**Critères :** sens conservé, vocabulaire simple, aucune information ajoutée.

**Corrigé 1.5 :** pas de corrigé unique — évaluation sur grille : chaque prompt suit les 4 étapes R.C.T.F. dans l'ordre / testé réellement / résultat exploitable sans retouche lourde / aucune donnée personnelle saisie.

---

## Module 2 — L'IA pour l'agent en centre d'appels (2 h)

### 2.1 Cas d'usage principaux

| Tâche | Apport de l'IA | Vigilance |
| Préparer un script d'appel | Structure accroche → besoin → offre → conclusion | Adapté à votre trame officielle |
| Jouer un client difficile (simulation) | Entraînement sans risque | Faire varier les scénarios |
| Reformuler un discours client | Reformulation active, empathie | Garder le sens exact |
| Rédiger la synthèse de l'appel dans le CRM | Gain de temps entre deux appels | Vérifier avant enregistrement |
| Répondre à une réclamation écrite | Réponse structurée et posée | Respecter la politique de l'entreprise |
| Créer des fiches réflexes / FAQ | Base de connaissances vivante | Validée par le management |

### 2.2 Démonstration guidée : l'IA comme partenaire d'entraînement

Le prompt « simulateur de client », construit avec les 4 étapes :

> **1. Rôle :** Tu vas jouer le rôle d'un client mécontent qui appelle un service client de téléphonie mobile.
> **2. Contexte :** Ta facture a doublé suite à un dépassement de forfait que tu contestes. Tu es irrité mais pas injurieux. Tu peux te calmer si je gère bien la situation, ou t'aggraver si je suis flou.
> **3. Tâche :** Joue le client tour par tour : attends ma réponse à chaque échange avant de réagir de façon réaliste. À la fin de la conversation, donne-moi un débrief avec 3 points forts et 3 axes d'amélioration.
> **4. Format :** Une réplique courte de client à chaque tour (2–3 phrases) ; le débrief final sous forme de 2 listes de 3 puces.

**Pourquoi ce prompt fonctionne :** chaque étape R.C.T.F. est présente — le rôle (client), le contexte (facture doublée + règles d'humeur), la tâche (jeu de rôle tour par tour + débrief), le format (répliques courtes, débrief en 2 listes).

### 2.3 Exercices — Module 2

**Exercice 2.1 — Compléter le script (15 min)**

Rédigez le prompt en 4 étapes pour obtenir 3 variantes d'accroche pour un client **en colère**, à insérer ici :

> « [ACCROCHE] — Je m'appelle [Prénom], je suis conseiller chez [Entreprise]. Pouvez-vous me confirmer vos nom et prénom ? … Comment puis-je vous aider aujourd'hui ? »

- **Rôle :** formateur en relation client.
- **Contexte :** accueil téléphonique d'un client qui appelle pour la troisième fois sur le même problème et est en colère ; ton posé et rassurant, sans promesse irréaliste.
- **Tâche :** proposer 3 variantes d'accroche à dire en début d'appel.
- **Format :** 3 phrases courtes numérotées (une par variante), prononçables à l'oral en moins de 10 secondes chacune.

**Exercice 2.2 — Simulation d'appel (30 min)**

Utilisez le prompt simulateur corrigé (2.2). Déroulez l'appel en 5 à 8 échanges. Puis demandez le débrief. Refaites un tour en corrigeant un des axes d'amélioration pointés.

**Exercice 2.3 — Reformulation empathique (15 min)**

Rédigez un prompt en 4 étapes (**Rôle** : formateur en communication ; **Contexte** : phrases de clients frustrés à traiter avec empathie, ton chaleureux ; **Tâche** : reformuler chaque phrase selon la technique « reconnaître l'émotion + reformuler le besoin + ouvrir vers la solution » ; **Format** : une reformulation par phrase, numérotées) pour ces 3 phrases :

1. « C'est la troisième fois que j'appelle pour le même problème ! »
2. « Votre application ne marche jamais, c'est du n'importe quoi. »
3. « On m'a promis un rappel hier, personne n'a appelé. »

**Exercice 2.4 — Synthèse CRM (15 min)**

Rédigez le prompt en 4 étapes : **Rôle** (assistant de rédaction CRM), **Contexte** (compte rendu brut dicté après un appel, à enregistrer dans le CRM ; ton factuel), **Tâche** (résumer en : Motif / Actions réalisées / Engagement pris / Prochaine étape + échéance), **Format** (4 lignes avec intitulés, 5 lignes maximum). Texte source :

> « euh donc client appelle pour box qui déco en permanence le soir, j'ai fait redémarrer la box, refait diagnostic, rien, j'ai ouvert incident technique réf 88214, relance prévue sous 72h, client veut être rappelé après 18h car travail dans la journée, il est très énervé, troisième appel cette semaine »

**Exercice 2.5 — Mini-projet : fiche réflexe (25 min)**

Rédigez le prompt en 4 étapes (**Rôle** : assistant du centre d'appels ; **Contexte** : fiche à l'usage des conseillers face à une demande de geste commercial, ton opérationnel ; **Tâche** : créer une fiche avec critères d'éligibilité à paramétrer, phrase d'annonce, alternatives au geste, phrases à éviter ; **Format** : une page, avec titres et listes à puces). Faites valider le résultat par le management avant diffusion.

### Corrigés — Module 2

**Corrigé 2.1 (exemples d'accroches pour client en colère) :**

1. « Bonjour, je comprends que vous nous appeliez à nouveau et je vais faire en sorte que cette fois nous trouvions une solution. »
2. « Bonjour, merci de votre patience malgré ce problème qui traîne. Je prends votre dossier en main dès maintenant. »
3. « Bonjour, je vois que notre service vous a déjà déçu — dites-moi tout, j'ai besoin de tous les détails pour régler cela définitivement. »

**Critères :** pas de promesse irréaliste, reconnaissance du problème, ton posé. Une accroche qui promet « tout régler » serait un piège.

**Corrigé 2.2 :** évaluation sur grille : respect du tour de parole / reformulation du besoin / gestion de l'émotion / proposition d'engagement clair (action + délai) / débrief exploitant réellement les points IA. Le débrief de l'IA est une base, pas un jugement définitif.

**Corrigé 2.3 (exemples de reformulations empathiques) :**

1. « Je comprends votre agacement : c'est la troisième fois que vous nous contactez pour ce même problème. Laissez-moi vérifier ce qui a déjà été fait pour ne pas repartir de zéro. »
2. « Vous avez l'impression que l'application vous met en échec à chaque fois. Décrivez-moi ce qui se passe exactement, je transmets l'anomalie si nécessaire. »
3. « Vous attendiez un appel hier et il n'est pas venu : je comprends votre déception. Je vérifie tout de suite le suivi de votre dossier et je vous confirme un créneau précis. »

**Critères :** émotion reconnue d'abord, aucun blâme, engagement concret en fin de phrase.

**Corrigé 2.4 (exemple de synthèse) :**

- **Motif :** déconnexions Internet récurrentes le soir (3ᵉ appel de la semaine).
- **Actions réalisées :** redémarrage de la box, diagnostic complet sans anomalie détectée.
- **Engagement pris :** incident technique ouvert, réf. 88214 ; relance prévue sous 72 h.
- **Prochaine étape :** rappel du client après 18 h (indisponible en journée).

**Point de vigilance :** vérifier que la référence et le délai annoncés au client correspondent bien à ce qui a été réellement dit.

**Corrigé 2.5 :** pas de corrigé unique — évaluation sur grille : prompt en 4 étapes R.C.T.F. / fiche lisible en 1 page avec titres et puces (format respecté) / critères distingués de la phrase d'annonce / alternatives proposées / « phrases à éviter » pertinentes / pas d'engagement hors politique.

---

## Module 3 — L'IA pour l'agent d'accueil (2 h)

### 3.1 Cas d'usage principaux

| Tâche | Apport de l'IA | Vigilance |
| Annonces standardisées (PAI, attente, fermeture) | Ton pro et constant | Lisibilité à l'oral : phrases courtes |
| Fiche d'orientation visiteurs | Orientation rapide et juste | À jour selon les services réels |
| Gestion des situations délicates | Scripts de réponse (attente longue, refus, conflit) | Adaptés à votre charte |
| Plan d'accès / consignes d'accueil | Mode d'emploi clair | Vérifier horaires et localisation |
| Accueil de personnes en situation de handicap | Formulations adaptées et inclusives | Ne jamais improviser un accompagnement |

### 3.2 Démonstration guidée : adapter un message à l'oral

Un message écrit n'est pas un message oral. Rédigez le prompt avec la classe en 4 étapes :

> **1. Rôle :** Tu es un expert en communication orale pour standard téléphonique.
> **2. Contexte :** Le service est fermé entre 12 h et 14 h ; les appels seront traités l'après-midi ; en cas d'urgence, un message peut être laissé sur la boîte vocale. Ton : chaleureux.
> **3. Tâche :** Transforme cette consigne en annonce orale pour un standard téléphonique.
> **4. Format :** 20 secondes maximum à l'oral, phrases courtes, une idée par phrase, adapté à une écoute distraite.

**Point pédagogique :** une annonce orale = une idée par phrase, vocabulaire simple, pas de subordonnées. C'est l'étape 4 (format) qui impose cette contrainte à l'IA.

### 3.3 Exercices — Module 3

**Exercice 3.1 — Kit d'annonces (20 min)**

Pour chacune des 4 annonces suivantes, rédigez un prompt en 4 étapes (**Rôle** : agent d'accueil expert en annonces ; **Contexte** : la situation + le ton chaleureux et professionnel ; **Tâche** : rédiger l'annonce ; **Format** : annonce orale de 15–20 s, phrases courtes) :

1. Message d'attente téléphonique (attente estimée : 5 minutes).
2. Annonce de fermeture exceptionnelle à 16 h (diffusée en salle d'attente).
3. Message de boîte vocale de fin de journée.
4. Annonce de rappel du respect du calme en salle d'attente (ton courtois, non culpabilisant).

**Exercice 3.2 — Fiche d'orientation (20 min)**

Rédigez le prompt en 4 étapes : **Rôle** (assistant du service accueil), **Contexte** (entreprise fictive : bâtiments A/B/C, 6 services — RH, comptabilité, technique, commercial, direction, IT ; ton clair et pratique), **Tâche** (créer une fiche d'orientation visiteurs avec interlocuteur de secours si absent), **Format** (un tableau à 4 colonnes : visiteur/demande, étage, bâtiment, interlocuteur de secours).

**Exercice 3.3 — Situations délicates (20 min)**

Pour chacune, rédigez un prompt en 4 étapes (**Rôle** : agent d'accueil expérimenté ; **Contexte** : situation décrite + ton calme et courtois ; **Tâche** : écrire un script de réponse ; **Format** : 5–6 phrases, prêt à dire à voix haute) :

1. Un visiteur sans rendez-vous insiste pour voir un dirigeant « 2 minutes, il me connaît ».
2. Une personne en attente depuis 40 min exprime son mécontentement devant d'autres visiteurs.
3. Un visiteur ne parle pas français ; il faut s'orienter vers une solution (outil de traduction, interprète, service dédié).

**Exercice 3.4 — Accessibilité (15 min)**

Rédigez le prompt en 4 étapes : **Rôle** (expert en écriture facile à lire — FALO), **Contexte** (annonce d'accueil destinée à tous les publics, y compris personnes en difficulté de lecture ; ton simple et bienveillant), **Tâche** (relire l'annonce standard et la rendre inclusive et facile à comprendre, sans jargon interne), **Format** (phrases de 15 mots maximum, une consigne par phrase).

**Exercice 3.5 — Mini-projet : livret d'accueil express (25 min)**

Assemblez les productions des exercices précédents (annonces, fiche d'orientation, scripts) en un livret d'accueil de 2 pages, avec en dernière section une **check-list d'ouverture** de l'accueil (ex. : allumer écran d'affichage, vérifier plan affiché, tester la boîte vocale…).

### Corrigés — Module 3

**Corrigé 3.1 (exemples) :**

1. *Attente* : « Bonjour et merci de votre appel. Tous nos conseillers sont actuellement en ligne. Votre attente est estimée à environ 5 minutes. Restez en ligne, votre appel sera pris en charge dans l'ordre d'arrivée. »
2. *Fermeture exceptionnelle* : « Madame, Monsieur, bonjour. En raison d'une fermeture exceptionnelle, notre service fermera aujourd'hui à 16 heures. Nous vous prions de bien vouloir nous excuser pour la gêne occasionnée et vous remercions de votre compréhension. »
3. *Boîte vocale* : « Vous êtes bien au service [X]. Nos bureaux sont fermés. Vous pouvez laisser un message après le signal sonore en précisant vos nom, coordonnées et votre demande : nous vous rappellerons dès l'ouverture, le [jour] à partir de [heure]. »
4. *Calme en salle d'attente* : « Madame, Monsieur, bonjour. Afin de préserver le calme de la salle d'attente pour le confort de tous, nous vous remercions de passer vos appels en mode silencieux et de privilégier un ton modéré. Nous vous remercions de votre compréhension. »

**Critères :** une idée par phrase, pas de jargon, durée compatible avec 15–20 s.

**Corrigé 3.2 (modèle attendu) :**

| Visiteur / demande | Étage | Bâtiment | Interlocuteur de secours |
| Paie, congés, recrutement | 2ᵉ | A | Assistante de direction (1ᵉʳ, B) |
| Factures, paiements | 1ᵉʳ | B | Standard → RH si indisponible |
| Intervention technique | RDC | C | Accueil technique (RDC, C) |
| Devis, commande, avant-vente | 3ᵉ | A | Commercial de garde (3ᵉ, A) |
| Direction, RDV direction | 4ᵉ | B | Assistante de direction (1ᵉʳ, B) |
| Mot de passe, matériel, connexion | 2ᵉ | C | Ticket IT via borne RDC |

**Critères :** exhaustif, interlocuteur de secours renseigné, format tableau respecté (4 colonnes).

**Corrigé 3.3 (scripts exemples) :**

1. « Je comprends que vous souhaitiez voir M. [X] rapidement. Il est actuellement en rendez-vous et je ne peux pas interrompre une réunion. Je vous propose deux options : je transmets immédiatement votre message et je demande qu'il vous rappelle aujourd'hui, ou je prends un rendez-vous dans son agenda. Laquelle préférez-vous ? »
2. « Je vois que vous attendez depuis longtemps et je le regrette sincèrement. Laissez-moi vérifier immédiatement ce qui bloque et je reviens vers vous d'ici quelques minutes avec une information précise. » (+ s'excuser du dérangement collectif si la situation a généré du bruit : proposer un espace plus calme.)
3. « Je veux bien vous aider. Un instant, je vais utiliser un outil de traduction / faire appel à un collègue qui parle votre langue. (montrer calmement le suivi sur papier/écran pour être compris) Si besoin, nous disposons d'un service d'interprétation que je peux solliciter. »

**Critères :** aucune promesse au-delà de ses attributions, alternatives proposées, ton calme.

**Corrigé 3.4 (exemple avant/après) :**

- *Avant :* « Bienvenue dans nos locaux. Les usagers sont priés de s'adresser à la banque d'accueil afin d'orienter leur démarche. »
- *Après :* « Bienvenue. Vous avez une question ? Venez au comptoir d'accueil. Une personne vous aide et vous indique où aller. Attendez votre tour si quelqu'un est déjà au comptoir. »

**Critères FALO :** phrases ≤ 15 mots, vocabulaire courant, une consigne par phrase.

**Corrigé 3.5 :** pas de corrigé unique — évaluation sur grille : livret 2 pages max / contenus cohérents avec les exercices 3.1–3.4 / check-list opérationnelle (actions vérifiables, ordre logique) / zéro donnée réelle d'entreprise.

---

## Module 4 — Éthique, sécurité et limites (transverse, 45 min)

### 4.1 Les règles d'or (à afficher à son poste)

1. **Jamais de données personnelles ou confidentielles** dans un outil IA non validé par l'organisation (RGPD) : noms réels, coordonnées, numéros de dossier sensibles, données de santé, éléments financiers. Anonymisez systématiquement (« M. X », « le client »).
2. **Toujours vérifier** : noms, dates, montants, références, délais, mentions légales. L'IA invente avec aplomb.
3. **Rester l'auteur** : tout ce qui sort porte votre signature — relecture obligatoire, ajustement du ton, responsabilité finale.
4. **Pas de décision automatisée** : l'IA conseille, l'humain décide (refus, remboursement, sanction…).
5. **Transparence** : respecter la politique de votre organisation sur l'usage de l'IA et informer si celle-ci l'exige.

### 4.2 Exercice final — Module 4 (20 min)

**Exercice A : « Bonne ou mauvaise pratique ? »** Classez ces 6 usages (Bonne / Mauvaise) :

1. Coller un e-mail de réclamation contenant le nom et l'IBAN du client pour demander à l'IA un projet de réponse.
2. Demander à l'IA de reformuler, avec des noms anonymisés, la même réclamation.
3. Utiliser la réponse de l'IA telle quelle, sans relecture, et l'envoyer au client.
4. Demander à l'IA de créer un script d'entretien de recrutement, validé ensuite par les RH.
5. Demander à l'IA « ce client a-t-il réellement droit au remboursement ? » et appliquer la réponse.
6. Préparer avec l'IA une check-list de fin de journée pour l'équipe.

**Corrigé A :**

1. **Mauvaise** — données bancaires et nominatives dans un outil non validé : anonymiser d'abord (M. X, « coordonnées bancaires »).
2. **Bonne** — usage conforme après anonymisation.
3. **Mauvaise** — aucune relecture : risque d'erreurs factuelles, de ton inadapté, d'engagements non couverts.
4. **Bonne** — l'IA prépare, l'expert (RH) valide : modèle idéal de collaboration humain-IA.
5. **Mauvaise** — décision automatisée : l'IA ne connaît ni vos contrats ni votre réglementation ; la décision appartient à l'humain.
6. **Bonne** — tâche interne, sans données personnelles, résultat vérifiable.

**Exercice B : « Rebuild le prompt »** — Remets chaque prompt vague en ordre R.C.T.F. :

1. « Fais-moi un truc pour la boîte vocale. »
2. « Résume ça et mets dans un tableau. »

**Corrigé B (exemples) :**

1. **Rôle :** Tu es assistant du service accueil. **Contexte :** nos bureaux sont fermés jusqu'à demain 9 h ; ton chaleureux. **Tâche :** rédige le message de la boîte vocale qui invite à laisser un message avec coordonnées et demande. **Format :** 4 phrases courtes, 15 secondes à l'oral.
2. **Rôle :** Tu es assistant du service administratif. **Contexte :** je dois présenter ces 5 demandes en réunion d'équipe ; ton neutre. **Tâche :** résume chaque demande en une ligne. **Format :** un tableau de 3 colonnes : demandeur, objet, échéance.

---

## Grille d'évaluation finale (pour le formateur)

| Critère | Points |
| Prompts rédigés selon les 4 étapes R.C.T.F., dans l'ordre | /4 |
| Contexte complet : situation et ton précisés | /3 |
| Format précisé : forme (e-mail, liste, tableau…) et longueur | /3 |
| Vérification systématique des sorties IA | /4 |
| Respect de la confidentialité (anonymisation) | /3 |
| Kits livrés (Module 1.5, 2.5, 3.5) complets | /3 |
| **Total** | **/20** |

---

## Aide-mémoire à imprimer (1 page)

**La procédure R.C.T.F. pour tout prompt :**

1. **Rôle** → « Tu es agent d'accueil / assistant du service client / formateur… »
2. **Contexte** → la situation **+ le ton** (mécontent, formel, chaleureux, factuel…)
3. **Tâche** → quoi faire exactement (rédige, résume, reformule, propose 3 variantes…)
4. **Format** → la forme **et** la longueur (un e-mail de 100 mots, une liste de 3 puces, un tableau à 3 colonnes, un texte de 20 s à l'oral)

**Rappels sécurité :**

- **Anonymisez** avant de coller quoi que ce soit.
- **Toujours vérifier** : noms, chiffres, dates, références.
- **Vous signez, vous répondez** : l'IA ne décide jamais.
- **Simulateur** : l'IA peut jouer le client pour vous entraîner.
