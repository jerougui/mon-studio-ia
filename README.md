# Studio IA — Paperclip + Claude Code / OpenCode sur GitHub Codespaces

Environnement cloud permettant d'orchestrer des agents de développement IA (**Claude Code**, **OpenCode**) via **Paperclip**, connectés aux modèles d'**OpenRouter** (DeepSeek, Claude, Qwen, etc.) sans consommer les ressources de votre PC local.

---

## 1. Temps de disponibilité et limites de la VM gratuite (GitHub Codespaces)

Un compte GitHub personnel gratuit inclut chaque mois :
* **Temps de calcul (Compute) :** **120 heures-cœur / mois**.
  * Sur une machine standard **2 cœurs (8 Go RAM)**, cela équivaut à **60 heures d'utilisation réelle** par mois (1 heure active = 2 heures-cœur).
  * Sur une machine **4 cœurs (16 Go RAM)**, cela équivaut à **30 heures d'utilisation réelle** par mois.
* **Stockage :** **15 Go-mois** par mois.
  * *Attention :* Un Codespace arrêté continue de consommer du stockage tant qu'il n'est pas supprimé. Le disque alloué d'une instance (souvent 32 Go) consomme rapidement ce quota s'il reste actif ou conservé plusieurs jours.
* **Mise en veille automatique :** Par défaut, le Codespace se met en veille après **30 minutes d'inactivité** (modifiable dans *GitHub Settings > Codespaces > Default idle timeout*).
* **Rétention :** Un Codespace arrêté est conservé **30 jours** par défaut avant suppression automatique (modifiable dans *Settings > Codespaces > Retention period*).
* **Suivi de consommation :** Consultez votre quota restant à tout moment dans **GitHub > Settings > Billing and plans > Codespaces**.

---

## 2. Installation et configuration (à faire une fois par Codespace)

### A. Installer Claude Code et OpenCode
Dans le terminal du Codespace, exécutez :

```bash
npm install -g @anthropic-ai/claude-code opencode-ai
```

### B. Configurer le routage OpenRouter pour Claude Code
Ajoutez les variables d'environnement dans `~/.bashrc` afin que Claude Code utilise votre clé OpenRouter au lieu d'un abonnement Anthropic :

```bash
cat << 'EOF' >> ~/.bashrc

# Configuration OpenRouter pour Claude Code
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="VOTRE_CLE_API_OPENROUTER"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek/deepseek-chat"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek/deepseek-chat"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek/deepseek-chat"
EOF
```

*(Remplacez `VOTRE_CLE_API_OPENROUTER` par votre clé `sk-or-v1-...`)*

### C. Recharger la configuration du terminal
Pour appliquer immédiatement les variables sans redémarrer le terminal :

```bash
source ~/.bashrc
```

---

## 3. Lancement de Paperclip

1. **Démarrer le serveur Paperclip** dans le terminal du Codespace :
   ```bash
   npx paperclipai run
   ```
   *(Lors du tout premier lancement, sélectionnez `Quickstart`, laissez le port par défaut `3100`, puis validez les options par défaut).*

2. Le serveur écoute désormais sur `http://127.0.0.1:3100` à l'intérieur de la VM.

---

## 4. Redirection de port (Accès depuis votre navigateur local)

L'interface web de Paperclip refusant l'accès via l'URL publique `*.app.github.dev` (sécurité `allowedHosts`), il faut créer un **tunnel SSH** depuis votre PC local.

### Prérequis sur votre PC local
Avoir installé **GitHub CLI (`gh`)** et être connecté (`gh auth login`).

### Créer le tunnel
Ouvrez un terminal **sur votre ordinateur (Windows/Mac/Linux)** et lancez :

```bash
gh codespace ssh -- -L 3100:localhost:3100
```

* Sélectionnez votre Codespace dans la liste si demandé.
* **Laissez cette fenêtre de terminal ouverte** tant que vous utilisez Paperclip.
* Ouvrez votre navigateur local sur : **[http://localhost:3100](http://localhost:3100)**

---

## 5. Paramétrage des agents dans Paperclip

1. **Création de l'entreprise / Agent CEO :**
   * Choisissez l'adaptateur **Claude** (`claude_local`).
   * Renseignez le modèle **`deepseek/deepseek-chat`** (ou le modèle OpenRouter configuré dans `~/.bashrc`).
   * Cliquez sur **Test** pour vérifier que Claude Code répond via OpenRouter, puis validez.
2. **Ajout d'agents supplémentaires (*Agents > + New Agent*) :**
   * **Working Directory :** Indiquez `/workspaces/mon-studio-ia` pour que les agents puissent lire et créer des fichiers dans votre dépôt.
   * **Pour un agent OpenCode (`opencode_local`) :** Ajoutez la variable `OPENROUTER_API_KEY` dans sa configuration et utilisez le format `openrouter/deepseek/deepseek-chat` (ou `openrouter/qwen/qwen3-coder:free`).

---

## 6. Bonnes pratiques pour économiser vos heures gratuites

1. **Arrêter la VM dès que vous avez fini :** Cliquez sur le nom du Codespace en bas à gauche de VS Code > **Stop Current Codespace** (ou via `gh codespace stop`).
2. **Sauvegarder votre code sur GitHub avant de supprimer :**
   ```bash
   git add .
   git commit -m "Sauvegarde du projet"
   git push
   ```
3. **Supprimer les anciens Codespaces :** Une fois votre travail poussé sur GitHub (`git push`), supprimez les Codespaces inutilisés depuis [github.com/codespaces](https://github.com) pour libérer immédiatement votre quota de **15 Go-mois** de stockage.
