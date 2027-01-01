<div align="center">
  <img src="assets/nexjob.png" width="100" alt="Icône Nexjob">
  <h1>Nexjob</h1>
  <p><strong>Postulez. Gardez le fil.</strong></p>
  <p>Un outil mobile de suivi de candidatures et d'édition de CV, avec assistance IA facultative.</p>
  <p><strong>Bêta Android</strong> · React Native · Expo · TypeScript · Google Gemini</p>
  <p>
    <a href="https://nexjob.andrea-beyer.fr/">Site officiel</a> ·
    <a href="https://github.com/AndreaBeyer/nexjob-website/releases">Bêta Android</a> ·
    <a href="README.md">🇬🇧 English</a>
  </p>
</div>

---

## Le projet

Une recherche d'emploi implique souvent de jongler entre les offres enregistrées, les CV, les dates d'entretien et les relances. Nexjob réunit ces étapes dans une seule application mobile. Le parcours essentiel fonctionne sans compte ni abonnement IA.

| Fonctionnalité | Ce qu'elle apporte |
| --- | --- |
| Tableau de bord | Enregistrer, rechercher et filtrer les offres, suivre leur statut, les entretiens et l'historique des actions. |
| Recherche d'emploi | Parcourir les sites pris en charge dans le navigateur intégré, extraire et conserver les annonces. |
| Éditeur de CV | Gérer son profil, ses expériences, formations et compétences ; choisir un modèle classique ou moderne et éditer les CV adaptés. |
| IA facultative | Avec sa clé Gemini personnelle, adapter un CV ou préparer une lettre de motivation, puis relire et modifier le résultat. |
| Exports de documents | CV PDF et PowerPoint, lettre Word, offre archivée en PDF, bilan des candidatures en Excel. |
| Rappels de relance | Rappels à J+10 après le passage au statut Envoyée ; aucun envoi automatique de message. |
| Sauvegardes | Sauvegarde facultative dans l'espace privé de l'application sur Google Drive, actuellement réservée aux testeurs autorisés. |

## Architecture technique

- **Mobile :** React Native, Expo SDK 58, TypeScript et Expo Router.
- **Architecture :** composants et hooks réutilisables, services métier séparés de l'interface, modèles typés pour profils, candidatures et statuts.
- **Génération documentaire :** géométrie A4 commune à l'aperçu du CV et aux exports PDF et PowerPoint ; lettres Word modifiables et bilan Excel.
- **Données :** AsyncStorage pour les candidatures locales ; SecureStore pour la clé Gemini facultative et les jetons d'autorisation Drive.
- **Intégrations :** WebView Android, notifications, sélection de documents et photos, API Gemini, OAuth Google Drive associé à une signature de distribution dédiée.
- **Qualité :** 65 tests automatisés couvrant notamment les exports, la sauvegarde, les statuts, les relances et le parcours de premier lancement ; vérification TypeScript réussie. APK signé installé sur un émulateur Android vierge : import d’un CV fictif, profil local enregistré et tableau de bord ouvert sans connexion Google. Le flux Drive ouvre le navigateur ; la sauvegarde/restauration avec un compte reste à valider par les testeurs.

Nexjob conserve les candidatures sur l'appareil par défaut. L'IA et Drive sont facultatifs. Les fonctions d'IA peuvent transmettre à Google les éléments du CV ou de l'offre nécessaires à la demande, via la clé API personnelle. Relisez les documents générés avant de les partager.

## Essayer la bêta Android

1. Ouvrez [la préversion](https://github.com/AndreaBeyer/nexjob-website/releases).
2. Téléchargez l'APK signé sur un appareil Android compatible (Android 7.0+, ARM64 ou x86-64).
3. Créez votre profil local, importez un CV DOCX ou PPTX, puis testez le tableau de bord et les documents.
4. Pour l'assistance IA, configurez votre clé Gemini personnelle et respectez les conditions applicables. Google Drive est encore en test OAuth fermé ; le reste de l'application fonctionne sans lui.

Il s'agit d'une **préversion**, non distribuée sur Google Play. Elle utilise un certificat de distribution dédié. Si vous avez une ancienne installation de développement, ne la désinstallez pas et n'effacez pas ses données pour contourner un conflit de signature : conservez d'abord vos données et sauvegardes.

## À propos de ce dépôt

Ce dépôt public contient le site de Nexjob, sa documentation et les APK de bêta. Le code source mobile reste privé ; les archives de sources générées par GitHub contiennent uniquement le site.

Projet personnel de développement mobile réalisé par [Andréa Beyer](https://andrea-beyer.fr/). Les retours sont les bienvenus.

[Politique de confidentialité](https://nexjob.andrea-beyer.fr/privacy-policy.html) · [Conditions d'utilisation](https://nexjob.andrea-beyer.fr/terms.html)
