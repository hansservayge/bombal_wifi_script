# Git & GitHub Cheatsheet

## 🛠 Basisconfiguratie (eenmalig)
```bash
git config --global user.name "Jouw Naam"
git config --global user.email "jouw@email.com"
```

- Privacy: overweeg je GitHub no‑reply e‑mail (Settings → Emails) zoals `12345678+username@users.noreply.github.com`.

## 📂 Nieuwe repo lokaal koppelen
```bash
git init                                # Maak een git repo in de huidige map
git remote add origin <url-van-repo>    # Koppel aan GitHub repo
git branch -M main                      # Zet hoofdbranch op 'main'
```

## 📄 Bestanden beheren
```bash
git status             # Bekijk status van wijzigingen
git add bestandsnaam   # Voeg specifiek bestand toe
git add .              # Voeg alle gewijzigde bestanden toe
git reset bestandsnaam # Haal bestand terug uit staging
```

## 💾 Committen
```bash
git commit -m "Korte duidelijke boodschap"
```

## ☁️ Pushen naar GitHub
```bash
git push -u origin main   # Eerste keer push (stelt upstream in)
git push                  # Volgende keren
```

## ⬇️ Binnenhalen (pull/fetch)
```bash
git pull origin main   # Haal en merge laatste wijzigingen
git fetch              # Haal updates op, zonder te mergen
```

## 🌿 Werken met branches
```bash
git branch                    # Toon lokale branches
git checkout -b feature-x     # Maak nieuwe branch en switch
git switch main               # Switch terug naar main
git merge feature-x           # Merge branch in huidige branch
git branch -d feature-x       # Verwijder branch lokaal
```

## 🧹 Herstellen / Undo
```bash
git checkout -- bestandsnaam   # Herstel bestand naar laatste commit
git reset --hard HEAD          # Herstel alles naar laatste commit (let op!)
git revert <commit-id>         # Maak commit ongedaan met nieuwe commit
```

## 🔎 Geschiedenis & verschillen
```bash
git log                 # Volledige geschiedenis
git log --oneline       # Korte geschiedenis
git diff                # Toon verschillen in werkdirectory
git diff bestandsnaam   # Verschillen in specifiek bestand
```

## 🚀 Veelgebruikte workflows
- Eerste upload naar lege repo:
  ```bash
  git init
  git add .
  git commit -m "Init"
  git branch -M main
  git remote add origin <url>
  git push -u origin main
  ```
- Repo heeft al README op GitHub:
  ```bash
  git pull --rebase origin main
  git push
  ```

## 🧾 .gitignore (voorbeelden)
```
# Logs
*.log

# macOS
.DS_Store

# Node
node_modules/

# Python
__pycache__/
*.pyc
```

## 🔐 Authenticatie tips
- Gebruik SSH keys of Git Credential Manager om makkelijk te pushen.
- Voor HTTPS kan een Personal Access Token nodig zijn (in plaats van wachtwoord).

## ❓ Snelle hulp
- Status checken: `git status`
- Remote controleren: `git remote -v`
- Branch tonen: `git branch`

