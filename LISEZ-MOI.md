# Apprends à lire l’arabe – mettre le site sur GitHub avec ma voix

## 1. Mettre le site en ligne (une seule fois)
1. Sur github.com, créez un dépôt **public** (par exemple `lire-arabe`).
2. Cliquez sur **Add file → Upload files**, glissez `index.html` et `mots.json`, puis **Commit changes**.
3. Allez dans **Settings → Pages**. Sous « Branch », choisissez `main` et `/ (root)`, puis **Save**.
4. Après environ une minute, le site est disponible à l’adresse
   `https://VOTRE-IDENTIFIANT.github.io/lire-arabe/`

Le micro ne fonctionne que sur une page en **https** : utilisez cette adresse (et pas le fichier ouvert directement).

## 2. Créer un jeton pour que l’application enregistre les fichiers sur GitHub
1. GitHub → votre photo → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. **Repository access** : *Only select repositories* → choisissez `lire-arabe`.
3. **Permissions → Repository permissions → Contents : Read and write**.
4. Choisissez une durée, validez, puis **copiez le jeton** (il n’est affiché qu’une fois).

## 3. Ajouter mes mots avec ma voix
1. Ouvrez le site, onglet **Mes mots**.
2. Écrivez le mot en arabe avec ses voyelles (ou « Prendre le mot du laboratoire »).
3. Appuyez sur **Enregistrer ma voix**, dites le mot, puis **Arrêter**. Vous pouvez **Réécouter** et recommencer.
4. Appuyez sur **Ajouter le mot** : il est gardé dans votre navigateur et apparaît dans un nouveau **Niveau « Mes mots »**.
5. Ouvrez **Réglages GitHub**, saisissez votre identifiant, le nom du dépôt, la branche (`main`) et le jeton.
6. Appuyez sur **Envoyer sur GitHub** : les fichiers son vont dans le dossier `audio/` et `mots.json` est mis à jour.
   Après environ une minute, vos mots et votre voix sont disponibles sur tous les appareils.

## Sans jeton (méthode manuelle)
- Pour chaque mot, le bouton ⬇ télécharge le fichier son (ne changez pas son nom).
- Sur GitHub, **Add file → Upload files** : placez ces fichiers dans le dossier `audio/` (créez-le en tapant `audio/` devant le nom du premier fichier).
- Dans l’application, **Télécharger mots.json**, puis remplacez le `mots.json` du dépôt par ce fichier.

## À savoir
- Le jeton reste uniquement dans le navigateur de l’appareil utilisé. Ne le partagez pas et n’utilisez pas cette fonction sur un appareil partagé.
- Pour supprimer un mot du site : retirez sa ligne dans `mots.json` et supprimez son fichier dans `audio/`.
- Pour les mots enregistrés, l’application joue **votre voix** ; pour les autres, elle utilise la voix de l’appareil.
- Le mode « Syllabe par syllabe » du laboratoire continue d’utiliser la voix de l’appareil, lettre par lettre.
