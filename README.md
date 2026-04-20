# TaskManager API

API REST de gestion de tâches développée avec **ASP.NET Core 8** et **Entity Framework Core**.  
Projet personnel réalisé pour illustrer la conception d'une API backend propre, testable et maintenable en C#/.NET.

---

## 🎯 Objectifs du projet

- Mettre en pratique une **architecture en couches** (Controllers → Services → Repositories)
- Exposer une **API REST** documentée via Swagger / OpenAPI
- Intégrer **Entity Framework Core** avec SQL Server (Code-First, migrations)
- Gérer correctement les **DTOs**, la validation, et les codes HTTP
- Produire un code **lisible, maintenable et conforme aux bonnes pratiques**

---

## 🛠️ Stack technique

| Composant | Technologie |
|-----------|-------------|
| Langage | C# 12 |
| Framework | ASP.NET Core 8 (Web API) |
| ORM | Entity Framework Core 8 |
| Base de données | SQL Server (LocalDB en dev) |
| Documentation API | Swashbuckle / Swagger |
| Logging | ILogger (Microsoft.Extensions.Logging) |
| Validation | Data Annotations |

---

## 📁 Architecture

```
src/TaskManager.API/
├── Controllers/        # Endpoints REST (TasksController)
├── Services/           # Logique métier (ITaskService, TaskService)
├── Data/               # DbContext, Repositories
├── Models/             # Entités du domaine (TaskItem)
├── DTOs/               # Objets de transfert (Create/Update/Response)
└── Program.cs          # Configuration, DI, middleware
```

**Principes appliqués :**
- Séparation des responsabilités (SoC)
- Injection de dépendances native ASP.NET Core
- Isolation du domaine via DTOs
- Async/await pour toutes les opérations I/O

---

## 🚀 Endpoints disponibles

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET`    | `/api/tasks`           | Liste toutes les tâches |
| `GET`    | `/api/tasks/{id}`      | Récupère une tâche par son ID |
| `POST`   | `/api/tasks`           | Crée une nouvelle tâche |
| `PUT`    | `/api/tasks/{id}`      | Met à jour une tâche existante |
| `DELETE` | `/api/tasks/{id}`      | Supprime une tâche |
| `GET`    | `/api/tasks/status/{status}` | Filtre les tâches par statut |

Documentation interactive disponible sur `/swagger` en mode développement.

---

## ⚙️ Installation et exécution

### Prérequis
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- SQL Server LocalDB (fourni avec Visual Studio) ou SQL Server Express

### Lancer le projet

```bash
# Cloner le repo
git clone https://github.com/PiriTnz/TaskManager-API.git
cd TaskManager-API/src/TaskManager.API

# Restaurer les dépendances
dotnet restore

# Appliquer les migrations (crée la base)
dotnet ef database update

# Lancer l'API
dotnet run
```

L'API sera accessible sur `https://localhost:5001` et Swagger sur `https://localhost:5001/swagger`.

---

## 📝 Exemple de requête

**Créer une tâche :**
```http
POST /api/tasks
Content-Type: application/json

{
  "title": "Préparer la présentation client",
  "description": "Finaliser les slides pour la réunion de vendredi",
  "dueDate": "2026-05-01T14:00:00",
  "status": "Pending"
}
```

**Réponse :**
```json
{
  "id": 1,
  "title": "Préparer la présentation client",
  "description": "Finaliser les slides pour la réunion de vendredi",
  "dueDate": "2026-05-01T14:00:00",
  "status": "Pending",
  "createdAt": "2026-04-20T10:15:00"
}
```

---

## 🔜 Améliorations prévues

- [ ] Ajout de l'authentification JWT
- [ ] Tests unitaires (xUnit + Moq)
- [ ] Pagination et filtres avancés
- [ ] Conteneurisation Docker
- [ ] CI/CD avec GitHub Actions

---

## 👤 Auteur

**Tanaz Piriaei** — Développeuse Backend .NET  
📧 tanazpiriaei@outlook.fr · 🔗 [LinkedIn](https://www.linkedin.com/in/tanaz-piriaei-b34b512a6)
