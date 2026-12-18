# Compte rendu — TP Git

Les commandes ci-dessous sont adaptées à Git for Windows et PowerShell. Le dépôt d'exercice créé pour ce TP est `TP_Git/HelloGit`. Les commandes Git y ont été réellement exécutées : dépôt initialisé sur `master`, commits créés, branche `firstBranch` créée et fusionnée dans `master`. Un projet Java Eclipse compatible a aussi été préparé. Les parties demandant un compte GitHub, un dépôt distant ou Eclipse ne sont pas simulées.

## Partie 1 — Installation, configuration et commandes locales

### Installation et consoles (questions 1 à 7)

Git for Windows fournit Git Bash, qui émule un environnement shell Unix (commandes comme `touch`, `ls` et `pwd`) et sait lancer les exécutables Windows. `cmd.exe` est l'interpréteur de commandes natif Windows, avec sa propre syntaxe et ses commandes (`dir`, `copy`, etc.). Git peut être utilisé depuis les deux consoles.

La forme correcte est `git --version`. La forme du sujet `git -- version` sépare incorrectement l'option : Git ne reconnaît pas une sous-commande `version`. Dans cet environnement, Git répond `git version 2.47.0.windows.1`.

`ReleaseNotes.html` est le document HTML installé avec Git for Windows qui décrit les changements d'une version, les corrections et les problèmes connus. Son contenu dépend de la version installée.

### Configuration system, globale et locale (questions 8 à 18)

`git config --list --show-origin` affiche les paramètres actifs et le fichier source de chacun. Les niveaux s'appliquent par portée et priorité : system (installation Git), global (utilisateur Windows), local (dépôt courant); local remplace global, qui remplace system pour une même clé.

- System : `C:\Program Files\Git\etc\gitconfig`, partagé par les utilisateurs de l'installation.
- Global : `C:\Users\user\.gitconfig`, fichier caché de l'utilisateur.
- Local : `.git\config`, propre au dépôt; il n'existe qu'après `git init`.

Le fichier system s'appelle `gitconfig` et n'a pas d'extension. Le fichier global s'appelle `.gitconfig`. `git config --system --edit` ouvre le fichier système dans l'éditeur configuré et peut nécessiter des droits d'écriture administrateur. `git config --global --edit` ouvre le fichier utilisateur. L'éditeur global observé ici est Visual Studio Code (`code --wait`). `git config --local --edit` hors d'un dépôt échoue car aucun fichier de configuration locale n'existe; dans `HelloGit`, il ouvre `.git/config`.

La configuration globale relevée contient déjà `user.name` et `user.email`; je les ai laissés inchangés. Pour les configurer sur votre machine, remplacez les valeurs d'exemple par les vôtres :

```powershell
git config --global user.name "Votre nom"
git config --global user.email "vous@example.com"
git config --global --get user.name
git config --global --get user.email
```

La ligne du PDF `git config --global use.name` contient une faute : la bonne clé est `user.name`. `git config --global user.name` sans valeur affiche la valeur déjà configurée. Comparer `git config --list --show-origin` avant et après montre que les paramètres `user.name` et `user.email` viennent du fichier global. N'éditez pas directement un fichier de configuration pendant qu'un éditeur Git est ouvert; réouvrez `git config --global --edit` après sauvegarde pour constater les valeurs.

Les commandes `git config --system`, `git config --global` ou `git config --local` seules sont incomplètes et affichent l'aide/une erreur d'arguments : il faut indiquer une action, par exemple `--list`, `--get`, `--edit` ou un couple clé-valeur.

### Initialiser, indexer et committer (questions 19 à 50)

`git init` crée le dossier caché `.git`, qui contient l'historique, les références de branches et la configuration du dépôt. Git Bash `touch README.txt` crée un fichier vide ou actualise sa date; en PowerShell, l'équivalent pratique est `New-Item README.txt -ItemType File`. L'éditeur graphique ou `Set-Content README.txt "Hi Git, I'm using you"` peut ensuite écrire son contenu.

`git status` distingue les fichiers non suivis, les changements non indexés et les changements prêts à committer. `git add README.txt` copie la version courante du fichier dans l'index (staging). `git rm --cached README.txt` le retire de l'index sans supprimer le fichier du disque. `git add *.txt` ajoute les fichiers texte correspondants du répertoire courant; `git add .` prépare les changements suivis et nouveaux sous le répertoire courant, en respectant `.gitignore`. Sans chemin, `git add` seul affiche son usage.

`git commit` enregistre un instantané des éléments indexés. Sans `-m`, Git ouvre son éditeur pour saisir un message; une sauvegarde avec message vide annule le commit. Des modifications non indexées ne sont pas incluses. Après modification, il faut d'abord `git add`, puis committer. `git commit -m "Message"` fournit le message directement. Une fois le commit effectué, `git status` affiche normalement un arbre de travail propre.

`.gitignore` indique à Git quels fichiers non suivis ne pas proposer. Les motifs du dépôt d'exercice sont `log.txt` et `/Build/`; `log.txt` de test et `Build/conf.txt` restent locaux et n'apparaissent pas dans `git status`. Un fichier déjà suivi n'est pas retiré par une règle d'ignore : il faut aussi l'enlever de l'index (`git rm --cached`). Les répertoires vides ne sont pas versionnés; Git suit des fichiers.

### Branches et fusion (questions 51 à 59)

`git branch firstBranch` crée une branche sans changer de branche courante. `git switch firstBranch` bascule dessus; `git checkout firstBranch` est l'ancienne forme équivalente. Chaque branche pointe vers un commit. Les fichiers reflètent le contenu de la branche sélectionnée.

Dans le dépôt préparé, `firstBranch` ajoute un titre à `index.html` et `Secondhtlmfile.html`. `master` reçoit un commit séparé, puis `git merge firstBranch` fusionne les changements. Le résultat est un commit de fusion; les changements des deux branches sont présents. Pour un conflit, Git marque les régions à corriger, puis il faut indexer le fichier résolu et terminer le commit de fusion.

L'historique local obtenu est consultable avec `git log --oneline --graph --decorate --all`. L'état final est propre sur `master`.

## Partie 2 — GitHub

Un dépôt GitHub contient les fichiers et l'historique, ainsi que des pages pour le code, les commits, les branches, les tags, les issues, les pull requests, les actions, les projets et les paramètres. Les onglets visibles varient selon les droits et les fonctionnalités activées.

`git remote` liste les noms des dépôts distants configurés; `git remote -v` affiche aussi leurs URL de lecture et d'écriture. Le dépôt `HelloGit` n'a pas de remote, donc les deux commandes n'affichent aucune ligne. Après avoir créé un dépôt vide sur GitHub, ajouter son URL et pousser la branche :

```powershell
git remote add origin https://github.com/<COMPTE>/<DEPOT>.git
git remote -v
git push -u origin master
```

GitHub ne prend plus le mot de passe du compte pour l'authentification Git HTTPS. Utilisez le navigateur/Git Credential Manager ou un jeton personnel; ne collez pas le jeton dans le dépôt. `-u` associe la branche locale à sa branche distante pour les prochains `git push` et `git pull`.

Les modifications locales ne changent pas le site GitHub avant un commit puis un push. `git pull` récupère et intègre les nouveaux commits distants; le second pull sans nouvelle modification distante indique que la branche est déjà à jour. `git clone <URL>` crée un nouveau dossier de travail avec les fichiers, l'historique et un remote `origin`.

`git log` affiche les commits et leurs métadonnées; `git log index.html` filtre l'historique à ce fichier; `--oneline` condense chaque commit; `--graph` dessine les branches/fusions; `-1` limite la sortie au dernier commit. `git gui` ouvre une interface graphique de staging et d'historique si cette option a été installée.

Renommer `README.txt` en `README.md` (avec `git mv README.txt README.md`, ou renommer dans l'explorateur puis `git add -A`) permet à GitHub d'interpréter le fichier comme Markdown et de le rendre sur la page du dépôt. Une ligne HTML telle que `<h1>My App</h1>` dans le Markdown est généralement rendue comme un titre HTML.

Les manipulations de compte, création du dépôt distant, push, édition depuis GitHub, clone dans un second emplacement et pull ne sont pas effectuées : aucun dépôt GitHub n'a été fourni. Les commandes ci-dessus sont prêtes dès que vous avez créé le dépôt et remplacé les marqueurs.

## Partie 3 — Eclipse et EGit

Eclipse et `javac` ne sont pas installés dans l'environnement disponible; l'installation d'EGit et les clics de l'interface ne peuvent donc pas être réalisés ici. Le dépôt `HelloGit` contient toutefois `.project`, `.classpath` et les sources `src/ma/estem/git/HelloGit.java` et `TestGit.java`. `HelloGit` affiche `Hello Git !`.

Dans Eclipse avec le plugin EGit, ouvrir la vue **Git Repositories**, choisir **Add an existing local Git repository** et pointer vers `TP_Git/HelloGit`. Pour le projet Java, importer le projet existant (ou partager le projet avec ce dépôt). L'arborescence `.git` est masquée par défaut dans certains explorateurs; elle conserve l'historique. `.gitignore` exclut les fichiers temporaires de Build et `bin`; `.project` et `.classpath` décrivent le projet Eclipse et ses chemins de compilation. Après un commit, le message apparaît dans l'historique; après configuration d'un remote, **Push to Upstream** publie les commits sur GitHub.
