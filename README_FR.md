# YEROCHAT — base complète du projet

YEROCHAT est une application Android indépendante de messagerie. Ce dossier contient :
- application Android native Kotlin + Jetpack Compose ;
- connexion et inscription Firebase par e-mail/mot de passe ;
- connexion par téléphone via vérification SMS Firebase ;
- conversations et messages Firestore ;
- signalement d'utilisateurs ;
- règles Firestore de base ;
- fonction Cloud Functions de limitation anti-spam ;
- workflow GitHub Actions pour compiler un APK.

## Limite importante
Ce ZIP est un projet source prêt à configurer, **pas un APK déjà compilé ni un serveur déjà hébergé**. Aucun tiers ne peut activer tes comptes, SMS, stockage ou notifications sans créer ton propre projet Firebase et y ajouter ses identifiants. Les appels audio/vidéo, notifications push et partage de fichiers nécessitent encore des intégrations et tests supplémentaires ; ils ne sont pas présentés comme fonctionnels dans cette version.

## Configuration obligatoire (à faire une seule fois)
1. Ouvre https://console.firebase.google.com/ et crée un projet `yerochat`.
2. Ajoute une application Android avec l'identifiant `com.yerogn.yerochat`.
3. Télécharge `google-services.json` et place-le dans `app/`.
4. Dans Firebase Authentication, active « E-mail/Mot de passe » et « Téléphone ».
5. Crée Firestore Database.
6. Dans Firestore, publie les règles du fichier `firebase/firestore.rules`.
7. Pour la fonction anti-spam, installe Firebase CLI sur un ordinateur ou un environnement compatible, puis déploie `firebase/functions`. Le téléphone seul peut être limité pour cette étape.
8. Pour compiler : ouvre le projet dans Android Studio et utilise Build > Build APK(s), ou pousse le projet sur GitHub et utilise l'onglet Actions.

## Construire depuis un téléphone
Tu as dit ne pas vouloir Termux ni ordinateur. Dans ce cas, tu peux conserver le ZIP et utiliser un service de compilation cloud depuis le navigateur, mais il faudra tout de même configurer Firebase et importer le projet. Kodular ne peut pas importer directement ce projet Android Studio : ce sont deux formats différents.

## Sécurité
- Ne publie jamais `google-services.json` dans un dépôt public si ton projet contient des paramètres que tu souhaites garder privés ; les clés Firebase côté client ne remplacent toutefois pas les règles de sécurité.
- Ne mets jamais de clé Admin Firebase dans l'application Android.
- Le signalement ne bannit pas automatiquement un utilisateur : il crée un dossier de modération. Les limitations doivent être proportionnées et révisables.
- Configure les règles et les quotas Firebase avant d'ouvrir l'application au public.
