# Billy — Politique de confidentialité

*Dernière mise à jour : 12 décembre 2026*

Billy est une application Android de suivi des prélèvements mensuels et des dépenses par carte,
développée par V1Blabs. Contact : v1bneuf@gmail.com.

## En bref

Billy n'a **ni serveur, ni compte utilisateur, ni publicité, ni outil de mesure d'audience**.
Le développeur ne reçoit, ne collecte et ne partage **aucune** de vos données. La version
distribuée par Google Play ne demande même pas l'accès à Internet.

## Ce que vous saisissez et où cela va

Les informations que vous saisissez dans Billy — prélèvements, montants, dates, dépenses,
catégories, budgets, solde et découvert autorisé, le nom que vous indiquez dans les réglages —
sont enregistrées :

- **dans un fichier que vous choisissez vous-même** au premier lancement, par le sélecteur de
  fichiers d'Android : sur le téléphone, ou sur un service de stockage comme Google Drive.
  Si vous le placez sur un tel service, c'est ce service qui le transporte et le conserve,
  selon ses propres règles de confidentialité ;
- **dans une copie locale sur le téléphone**, pour que Billy s'ouvre même sans réseau.

Si vous partagez ce fichier avec quelqu'un, cette personne peut lire son contenu, sauf si la
base est chiffrée et qu'elle n'a pas la phrase secrète. Billy ne partage rien de lui-même.

## Base partagée entre plusieurs téléphones

Pour gérer l'accès à une base partagée, Billy attribue à chaque téléphone un **identifiant
aléatoire**, sans lien avec le téléphone, son numéro ou votre compte Google. Il est écrit dans
le fichier de la base, avec le nom indiqué dans les réglages et la date de la dernière
ouverture, pour que le propriétaire de la base puisse accepter ou retirer un téléphone.

## Chiffrement

Le propriétaire d'une base peut la chiffrer avec une phrase secrète (AES-256-GCM, clé dérivée
par PBKDF2-HMAC-SHA256). La phrase secrète ne quitte jamais le téléphone : seule la clé qui en
est tirée y est conservée, elle-même protégée par le coffre de clés d'Android.

Le propriétaire peut y joindre un **indice** pour se souvenir de la phrase. Cet indice est
écrit en clair dans le fichier de la base : toute personne qui y a accès peut le lire.

## Relevés bancaires

Si vous importez un relevé de compte (fichier `.xlsx`), il est lu **sur le téléphone
uniquement** pour repérer les prélèvements réguliers. Seuls ceux que vous choisissez d'ajouter
sont enregistrés ; le relevé lui-même n'est ni copié ni envoyé.

## Autorisations demandées

- **Notifications** : rappel des prélèvements à pointer, et avertissement quand un nouveau
  téléphone ouvre votre base.
- **Lancement au démarrage** : reprogrammer ces rappels après un redémarrage du téléphone.

## Sauvegarde Android

Si la sauvegarde de votre téléphone est activée, Android peut y inclure la copie locale de
Billy. Cette sauvegarde est gérée par Google pour votre compte, et chiffrée avec le code de
verrouillage de votre téléphone.

## Supprimer vos données

Supprimez le fichier de la base là où vous l'avez enregistré, puis désinstallez Billy : la
copie locale est effacée avec l'application. Aucune donnée n'est conservée ailleurs par le
développeur, puisqu'il n'en reçoit aucune.

## Enfants

Billy s'adresse aux adultes qui gèrent un budget. Elle n'est pas destinée aux enfants.

## Modifications

En cas de changement, cette page est mise à jour et sa date modifiée.
