← [[Home]]

# 🐙 GitHub Service

Cette page décrit l’utilisation du **service GitHub** dans l’application.  
Elle explique **où trouver les informations nécessaires** pour le faire fonctionner, et **comment créer les éléments de type _trigger_** liés à ce service.

---

## ⚙️ Présentation générale

Le **service GitHub** permet de connecter un dépôt GitHub à la plateforme pour déclencher des automatisations (Areas) lors d’événements comme :

- un **push** sur une branche  
- la création ou mise à jour d’une **Pull Request**  
- la création ou fermeture d’une **Issue**

Le backend crée et gère automatiquement des **webhooks GitHub**, qui envoient les événements à la plateforme.

---

## 🧩 Structure d’un Trigger GitHub

### Exemple

```json
{
  "service_name": "github",
  "name": "github_pull_request",
  "description": "Trigger on a pull_request event",
  "trigger_type": "webhook",
  "input": {
    "owner": "Timeotr",
    "repo": "testarea",
    "event": "pull_request"
  }
}
```

### Champs d’entrée

| Champ | Type | Obligatoire | Description |
|-------|------|--------------|--------------|
| `owner` | `string` | ✅ | Nom du propriétaire du dépôt (utilisateur ou organisation GitHub). |
| `repo` | `string` | ✅ | Nom du dépôt GitHub. |
| `event` | `string` | ❌ *(défaut : "push")* | Type d’événement GitHub à écouter. Valeurs possibles : `"push"`, `"pull_request"`, `"issues"`. |


Si `event` n’est pas renseigné ou invalide, il sera automatiquement remplacé par `"push"`.

---

### 🧠 Événements supportés

| Événement | Description |
|------------|--------------|
| `push` | Déclenché lors d’un *push* sur le dépôt. |
| `pull_request` | Déclenché lors de la création, mise à jour ou fermeture d’une *Pull Request*. |
| `issues` | Déclenché lors de la création, fermeture ou modification d’une *Issue*. |

---

### 🔐 Authentification

Le service GitHub utilise un **token d’accès** pour communiquer avec l’API GitHub.  
Deux modes sont possibles :

1. **Token personnel (PAT)** défini dans les variables d’environnement :

```
GITHUB_PAT
GITHUB_PERSONAL_ACCESS_TOKEN
GITHUB_TOKEN
GH_TOKEN
```

2. **Token OAuth GitHub** stocké en base de données pour l’utilisateur connecté.

  🚫 Si aucun token n’est disponible, la création du webhook échouera (`401 Unauthorized`).



---

## 🔄 Création d’un Webhook

Lorsqu’un **trigger GitHub** est créé, le **backend** exécute les étapes suivantes :

1. 🔑 Récupère le **token GitHub** de l’utilisateur.  
2. 📡 Envoie une requête à l’API :

```
POST https://api.github.com/repos/{owner}/{repo}/hooks
```
