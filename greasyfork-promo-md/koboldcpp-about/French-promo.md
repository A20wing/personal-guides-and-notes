# Script Tampermonkey de traduction complète pour KoboldCpp

Script de localisation multilingue pour l'interface Web de **KoboldCpp** (http://localhost:5001/). Aucune modification des fichiers d'origine n'est requise : il suffit de télécharger le script correspondant à votre langue et de l'importer dans Tampermonkey pour traduire intégralement l'interface Web locale de KoboldCpp.

#### ✨ Caractéristiques principales

* **Couverture complète des options** : Couvre tous les menus de base, paramètres de génération, réglages avancés et fenêtres contextuelles de l'interface Web http://localhost:5001/, éliminant la barrière de l'anglais.
* **Traduction non intrusive** : Remplace dynamiquement le texte côté navigateur via un script Tampermonkey, sans affecter le fonctionnement du programme original KoboldCpp ni ses futures mises à jour.
* **Prêt à l'emploi** : Aucune configuration complexe requise. Téléchargez le script `.user.js` et importez-le directement dans votre gestionnaire de scripts pour qu'il prenne effet automatiquement.
* **Support multilingue** : Prend actuellement en charge le chinois, le japonais, le russe, l'espagnol (Amérique latine) et le français. Veuillez télécharger le script correspondant à la langue souhaitée.
* **Compatibilité inter-versions** : Ce script fonctionne par remplacement de dictionnaire. Tant que les textes de l'interface sur le port 5001 ne subissent pas de changements majeurs, la traduction restera majoritairement fonctionnelle. À l'exception de très rares phrases dont le formatage HTML complexe rend la traduction difficile, la quasi-totalité de l'interface est traduite.

#### 🚀 Installation et utilisation

#### Étape 1 : Installer un gestionnaire de scripts

Assurez-vous que votre navigateur dispose d'une extension prenant en charge les UserScripts (compatible avec Chrome, Edge, Firefox et autres navigateurs courants) : 

* Il est recommandé d'installer **Tampermonkey** ou **Violentmonkey**.

#### Étape 2 : Télécharger le script (Faites défiler tout en bas de la page pour trouver le lien de téléchargement direct 👇⬇️
Ou [cliquez ici pour accéder directement au dépôt d'origine](https://github.com/A20wing/personal-guides-and-notes/tree/main/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts) afin de trouver le fichier du script Tampermonkey 📦)

#### Étape 3 : Importer dans Tampermonkey

1. Cliquez sur l'icône de l'extension Tampermonkey en haut à droite de votre navigateur et accédez au **Tableau de bord**.
2. Allez dans l'onglet **Utilitaires**, cliquez sur **Importer depuis un fichier**, sélectionnez le fichier `.user.js` que vous venez de télécharger et confirmez l'installation (vous pouvez également glisser-déposer directement le fichier sur la page du tableau de bord). 

  * *Méthode alternative : Dans le tableau de bord Tampermonkey, cliquez sur « Ajouter un nouveau script », copiez-collez directement le code depuis le dépôt et appuyez sur `Ctrl + S` pour enregistrer.*

#### Étape 4 : Ouvrir la page Web pour appliquer

1. Lancez votre programme KoboldCpp.
2. Accédez à l'adresse Web par défaut dans votre navigateur : http://localhost:5001/
3. Assurez-vous que le script est **activé** dans le tableau de bord Tampermonkey, puis actualisez la page pour voir l'interface entièrement traduite.

#### ⚙️ Configuration d'un port personnalisé

* Par défaut, ce script s'applique à `http://localhost:5001/*` (ainsi qu'à `http://127.0.0.1:5001/*`).
* Si vous avez modifié le numéro de port par défaut lors du lancement de KoboldCpp (par exemple vers `5002`) ou si vous y accédez via une adresse IP locale, modifiez simplement le script dans le tableau de bord Tampermonkey et ajoutez une ligne correspondante dans la section `// @match` en en-tête, par exemple : 

```javascript
// @match        http://localhost:votre_numéro_de_port/*
```

#### 🤝 Retours et contributions

Étant donné le rythme rapide des mises à jour de KoboldCpp, si vous remarquez des options non traduites, des décalages de texte dans les nouvelles versions ou si vous souhaitez ajouter d'autres langues, n'hésitez pas à ouvrir une **Issue** ou à soumettre une **Pull Request** pour contribuer à l'amélioration du projet ! 

#### 📄 Licence Open Source

Ce projet est distribué sous licence MIT (MIT License).

### 🖼️ Aperçu de la traduction complète en français de KoboldCpp

<img src="https://github.com/user-attachments/assets/9d6624e6-145c-4861-a276-d9d9839984f4" width="400">
<img src="https://github.com/user-attachments/assets/aba02fc9-b98f-4ec4-9753-1577cc7f8448" width="400">

