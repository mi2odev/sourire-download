# Sourire : guide d'utilisation

Ce guide s'adresse à toute l'équipe du cabinet. Les noms entre « guillemets » sont ceux que vous voyez à l'écran. Dans
chaque page, le bouton « Aide » (ou la touche F1) explique ce que vous voyez et rappelle les raccourcis.

1. [Premier démarrage](#1-premier-démarrage)
2. [Une journée au cabinet](#2-une-journée-au-cabinet)
3. [Le dossier du patient](#3-le-dossier-du-patient)
4. [Plans de traitement et devis](#4-plans-de-traitement-et-devis)
5. [Ordonnances, certificats, consentements](#5-ordonnances-certificats-consentements)
6. [Images](#6-images)
7. [Laboratoire](#7-laboratoire)
8. [Stock et stérilisation](#8-stock-et-stérilisation)
9. [Caisse](#9-caisse)
10. [Messages et rappels](#10-messages-et-rappels)
11. [Rapports](#11-rapports)
12. [Sauvegardes](#12-sauvegardes)
13. [Utilisateurs, droits et sécurité](#13-utilisateurs-droits-et-sécurité)
14. [Licence](#14-licence)
15. [Raccourcis](#15-raccourcis)
16. [Questions fréquentes](#16-questions-fréquentes)

## 1. Premier démarrage

Au premier lancement, huit étapes préparent l'application :

1. **La langue** : français, arabe ou anglais. Elle se change à tout moment avec le globe, en haut de l'écran.
2. **Votre cabinet** : nom, adresse, téléphones, logo. Ils apparaissent sur tous les documents imprimés.
3. **Les dentistes** : au moins un. Le premier est lié au compte du propriétaire.
4. **La couleur** de l'application.
5. **Les horaires et les fauteuils** : l'agenda refuse les rendez-vous en dehors de ces horaires.
6. **Le catalogue des actes** : un catalogue d'exemple ou un catalogue vide.
7. **Le compte du propriétaire** : il a tous les droits. Choisissez un mot de passe solide.
8. **Le code de récupération**.

> **Notez le code de récupération et gardez-le hors de l'ordinateur.** Vos données et vos sauvegardes sont chiffrées. Sans ce
> code, une sauvegarde ne peut pas être ouverte sur un autre ordinateur, et personne ne peut le retrouver à votre place.

Le tableau de bord affiche ensuite la carte « Premiers pas ». Avant de recevoir des patients :

- **Vérifiez les actes et les prix** (« Paramètres » → « Actes et prix »). Les prix d'exemple sont marqués « exemple » tant que
  vous ne les avez pas vérifiés : ce ne sont pas des tarifs réels.
- **Vérifiez les modèles** d'ordonnances, de certificats et de consentements. Les textes sont sous la responsabilité du dentiste.
- **Choisissez le dossier de sauvegarde**, de préférence sur un disque externe.
- **Créez un compte par personne** (« Paramètres » → « Utilisateurs »).

Vous avez déjà une liste de patients ? « Patients » → « Importer Excel » : téléchargez le modèle, remplissez-le, puis vérifiez les
lignes affichées avant de valider l'import.

## 2. Une journée au cabinet

### Le matin
Le **tableau de bord** montre les rendez-vous du jour et la liste « À traiter » : impayés, travaux de laboratoire en retard,
stock bas, sauvegarde en retard… Un clic sur une ligne ouvre l'endroit où la traiter.

Ouvrez la caisse (« Caisse » → « Ouvrir la caisse ») et indiquez le fond de caisse. Sans caisse ouverte, aucun paiement n'est
possible ; l'application propose de l'ouvrir au premier paiement.

### Agenda → salle d'attente → séance → paiement → documents

1. **Prendre un rendez-vous.** Dans « Agenda », cliquez sur un créneau libre. Choisissez le patient et les actes : la durée est
   calculée. Pour quelqu'un qui appelle pour la première fois, « Nouveau patient » ne demande que le nom et le téléphone. « Prochain créneau libre » propose les dix premiers créneaux possibles. Glissez un rendez-vous pour le déplacer, tirez son bord pour changer la durée.
2. **Le patient arrive.** Dans « Salle d'attente », cliquez sur « Arrivé ». Le temps d'attente passe à l'orange puis au rouge.
   « Sans rendez-vous » ajoute une urgence. « Écran des patients » affiche la file sur un deuxième écran, avec le prénom
   et l'initiale seulement.
3. **La séance.** Le dentiste ouvre la séance depuis la salle d'attente ou le dossier. Les actes prévus du plan accepté sont proposés
   en premier ; un acte ajouté vient du catalogue. L'anesthésie et le matériel sont retirés du stock, en commençant par le lot qui périme
   le premier. Écrivez la note clinique, puis « Terminer la séance » : l'odontogramme, le plan, le solde et les rappels sont mis à jour.
4. **Le paiement.** Encaissez à la fin de la séance, ou avec « Encaisser » dans le dossier. Le reçu s'imprime en A5 ou sur ticket 80 mm.
5. **Les documents.** Ordonnance, certificat, consentement et feuille de soins se préparent dans l'onglet « Documents ».

### Le soir
Dans « Caisse », clôturez la caisse : comptez les espèces, l'application calcule l'écart et imprime le rapport du jour. En fermant
l'application, une sauvegarde est faite automatiquement.

## 3. Le dossier du patient

En haut du dossier restent toujours visibles : l'identité, le solde, le prochain rendez-vous et, en rouge, les **alertes médicales**.

| Onglet | Contenu |
|---|---|
| Résumé | L'essentiel, la famille, les prochains rendez-vous, les dernières images et les actions courantes |
| Anamnèse | Le questionnaire médical. Chaque enregistrement crée une nouvelle version ; deux versions se comparent |
| Odontogramme | Les dents : existant, prévu, réalisé, et l'état à n'importe quelle date passée |
| Plans & devis | Les plans de traitement |
| Séances | Les séances, les actes et les notes |
| Images | Radios et photos |
| Documents | Ordonnances, certificats, consentements, feuilles de soins |
| Paiements | Le compte du patient, les reçus et les factures |
| Rendez-vous, Laboratoire, Historique | Le reste du suivi |

**Odontogramme.** Cliquez sur une dent ou sur une face. Ctrl + clic, ou un glisser, choisit plusieurs dents (un bridge par exemple). Les
touches 1 à 9 appliquent les états favoris. La mâchoire est toujours vue de face, même en arabe : la droite du patient est à gauche.

**Notes cliniques.** Une note se verrouille après 24 heures (réglable). Ensuite, on ne peut plus que lui ajouter un additif daté et
signé. Rien n'est effacé.

**Famille.** « Lier à un parent » regroupe une famille et affiche son solde commun.

**Doublons.** L'application prévient quand le téléphone, ou le nom et la date de naissance, existent déjà. Le propriétaire peut fusionner
deux dossiers.

## 4. Plans de traitement et devis

1. « Nouveau plan », puis ajoutez les actes, ou prévoyez-les directement sur l'odontogramme.
2. Rangez-les par phases, avec une remise si besoin. Au-delà d'un pourcentage réglable, une autorisation est nécessaire.
3. « Créer une option » prépare une autre solution (implant ou bridge, par exemple). **Accepter une option refuse les autres.**
4. Passez le plan à « Présenté » : le devis reçoit son numéro et sa date de validité. Puis « Imprimer le devis », en français ou en
   arabe. Quand le patient signe, passez le plan à « Accepté ».
5. « Échéancier » : un acompte et des mensualités. Leur somme est toujours égale au total. Les échéances en retard apparaissent dans
   « À traiter ». Pour l'orthodontie, les contrôles mensuels sont proposés à la prise de rendez-vous.

Seuls les actes **réalisés** entrent dans le solde du patient. Ce qui est prévu est affiché à part.

## 5. Ordonnances, certificats, consentements

- **Ordonnance** : choisissez les médicaments ou un de vos modèles, et écrivez la posologie. L'application ne propose **aucune posologie**.
- **Allergies** : si un médicament correspond à une allergie du patient, un avertissement bloque l'ordonnance. Il faut écrire une raison
  pour continuer ; elle est enregistrée dans le journal. Cette vérification compare des mots : elle aide le dentiste, elle ne le remplace pas.
- **Certificats** : à partir de vos modèles (« Paramètres » → « Modèles de documents »).
- **Consentements** : imprimez, faites signer, puis indiquez la date de signature et ajoutez le document scanné.
- **Feuille de soins** : la liste des actes d'une période, avec leur clé. Sa présentation se règle dans « Paramètres » → « Feuille de soins ».

Tout document imprimé est numéroté et archivé. Une réimpression porte la mention « DUPLICATA ».

## 6. Images

Quatre façons d'ajouter une image : « Importer des images », glisser des fichiers sur l'onglet, « Coller », ou « Caméra » (le
bouton apparaît quand une caméra est branchée).

**Dossier surveillé** : si votre logiciel de radio enregistre ses images dans un dossier, indiquez-le dans « Paramètres » → « Images ».
À chaque nouvelle image, l'application demande à quel patient elle appartient. Le fichier d'origine n'est jamais retiré. Les fichiers
DICOM ne sont pas lus : exportez en JPEG, PNG ou TIFF.

La visionneuse permet de zoomer, tourner, régler la lumière, inverser, mesurer (après avoir calibré sur une longueur connue), comparer
deux images et montrer l'image sur un deuxième écran. L'original n'est jamais modifié.

## 7. Laboratoire

« Nouveau travail » : patient, laboratoire, type, dents, teinte, dates et prix. Imprimez le bon et joignez-le à l'empreinte ; il ne
contient aucune donnée médicale. « Étape suivante » fait avancer le travail : envoyé, reçu, essayé, posé. L'application signale les
retards et prévient si la pose est prévue avant la date de retour.

Le relevé du laboratoire indique ce que vous devez. Un règlement noté ici est aussi compté dans les dépenses : ne le saisissez pas deux fois.

## 8. Stock et stérilisation

« Entrée de stock » enregistre une livraison : lots, péremptions, prix. Les alertes signalent le stock bas et les péremptions proches. **Un lot
périmé ne peut pas être utilisé.** Après un inventaire, tapez la quantité comptée : l'application calcule la différence.

La stérilisation (module à activer dans « Paramètres » → « Modules ») garde les cycles de l'autoclave et les kits utilisés pour chaque patient. Les
kits d'un cycle non conforme sont signalés.

## 9. Caisse

- **Ouvrir** avec le fond de caisse, **encaisser** pendant la journée, **clôturer** le soir en comptant les espèces.
- En cas d'écart, un commentaire est obligatoire.
- « Dépense » enregistre un achat, payé ou non avec l'argent de la caisse, avec une photo de la facture.
- **Un reçu ne se supprime pas** : il s'annule, avec une raison et l'autorisation nécessaire. Il garde son numéro et porte la mention « ANNULÉ ».
- Un montant supérieur au solde n'est accepté que comme avance, après confirmation.
- « Relevés dentistes » calcule la part des dentistes associés.

## 10. Messages et rappels

« Messages » prépare les messages du jour : rappels de rendez-vous, contrôles, devis sans réponse, échéances, prothèses prêtes. « Ouvrir
WhatsApp » ouvre la conversation avec le texte écrit : **c'est vous qui appuyez sur Envoyer**. « Copier » sert pour un SMS. L'envoi par
WhatsApp a besoin d'Internet ; tout le reste de l'application fonctionne sans.

« Agenda » → « Rappels et relances » liste les patients à revoir, les plans acceptés sans rendez-vous et les devis sans réponse.

## 11. Rapports

Choisissez un rapport et une période, puis imprimez ou exportez vers Excel. Le bénéfice du résumé mensuel est une **estimation** :
encaissements moins dépenses et travaux de laboratoire. Il ne remplace pas votre comptable.

Un fichier Excel exporté n'est plus protégé : gardez-le en lieu sûr.

## 12. Sauvegardes

Une sauvegarde est faite au premier démarrage de chaque jour et à la fermeture. Dans « Paramètres » → « Sauvegardes » :

- choisissez le dossier, et un **deuxième dossier** sur un autre disque ;
- « Sauvegarder maintenant » et « Sauvegarder dans un autre dossier (clé USB)… » ;
- « Restaurer » : la sauvegarde est vérifiée, l'état actuel est d'abord sauvegardé, puis l'application redémarre.

> **Une sauvegarde sur le même disque ne protège ni d'une panne ni d'un vol.** Branchez un disque externe et emportez une copie
> hors du cabinet. Une fois par trimestre, vérifiez que le code de récupération est toujours à sa place.

**Changer d'ordinateur** : installez Sourire sur le nouveau, puis, à la première étape, « Restaurer une sauvegarde d'un dossier… » et saisissez
le code de récupération. La licence est liée à l'ordinateur : demandez une nouvelle clé au vendeur.

## 13. Utilisateurs, droits et sécurité

| Rôle | En résumé |
|---|---|
| Dentiste propriétaire | Tout |
| Dentiste associé | Ses patients, son agenda et son relevé ; pas les utilisateurs, la licence ni la sécurité |
| Assistante / secrétaire | Agenda, salle d'attente, dossiers administratifs, paiements, stock, messages ; pas les notes cliniques ni les informations confidentielles |
| Comptable | Rapports, paiements et dépenses, en lecture seule |

Les droits se règlent dans « Paramètres » → « Droits par rôle ». Après 5 mots de passe faux, le compte est bloqué 15 minutes. L'écran se
verrouille après 10 minutes sans activité ; un code PIN permet de revenir vite. Le journal d'activité garde qui a fait quoi, et ne peut
pas être modifié.

## 14. Licence

L'application fonctionne 14 jours sans licence, avec toutes ses fonctions. Dans « Paramètres » → « Licence », envoyez le « Code de cet ordinateur » au
vendeur par [WhatsApp](https://wa.me/213542866839), puis collez la clé reçue et cliquez sur « Activer ».

À la fin de l'essai ou de la licence, l'application passe en **lecture seule** : vous pouvez toujours consulter, chercher, imprimer, exporter
et sauvegarder. Vos données restent à vous.

## 15. Raccourcis

| Touches | Action |
|---|---|
| Ctrl + K | Recherche partout : patients, reçus, documents, travaux |
| Ctrl + 1 à 9 | Pages principales |
| Ctrl + N / S / P | Nouveau / enregistrer / imprimer |
| F5 | Actualiser |
| Alt + ← | Page précédente |
| Ctrl + L | Verrouiller |
| Échap / Entrée | Fermer / valider une fenêtre |
| F1 | Aide |

## 16. Questions fréquentes

**Le rendez-vous est refusé.** Le message dit pourquoi : horaires, jour férié, absence, dentiste, fauteuil ou patient déjà pris.
Les horaires se changent dans « Paramètres ».

**J'ai encaissé un mauvais montant.** Annulez le reçu avec une raison, puis refaites-le.

**J'ai terminé une séance trop vite.** « Rouvrir la séance » permet de la corriger tant que la note n'est pas verrouillée.

**J'ai oublié mon mot de passe.** Le propriétaire peut en donner un nouveau dans « Utilisateurs ». Le mot de passe du propriétaire, lui, ne
peut pas être retrouvé : créez-lui un deuxième compte propriétaire et gardez son mot de passe en lieu sûr.

**Une personne quitte le cabinet.** Désactivez son compte. Son nom reste dans l'historique.

**Le texte est trop petit.** « Paramètres » → « Langue et affichage » → taille du texte. Le thème sombre se trouve au même endroit.

**Peut-on utiliser Sourire sur deux ordinateurs ?** Non, cette version travaille sur un seul ordinateur.

**Où sont mes données ?** Dans `%LOCALAPPDATA%\Sourire`, chiffrées, sur cet ordinateur et pour ce compte Windows. Rien n'est envoyé sur Internet.

**Que se passe-t-il si je désinstalle ?** Les données sont gardées, sauf si vous cochez « Supprimer aussi toutes mes données ».

---

[Retour à la page de Sourire](../README.md) · [العربية](GUIDE-AR.md)
