# Module 1 : Saisie et Structure (Input & Markup)

| 📄 Fiche Technique du Module 1 | |
| :--- | :--- |
| **Responsable** : Abada Zine Eddine Ahmed | |
| **Composants** : HTML5 Semantic Elements, Input Field, Submit Button | |
| **Statut** : Validé et Intégré | |

---

## 1. Description du Module
Le **Module 1** constitue le point d'entrée principal de l'application To-Do List. Il est chargé de fournir la structure HTML fondamentale qui permet à l'utilisateur d'interagir visuellement avec l'application et de saisir de nouvelles tâches.

## 2. Structure HTML (Exemple d'implémentation)
Le code s'appuie sur des balises sémantiques propres pour garantir l'accessibilité et la clarté du DOM :

```html
<div class="todo-container">
    <h1>Ma To-Do List</h1>
    <div class="input-section">
        <input type="text" id="taskInput" placeholder="Ajouter une nouvelle tâche..." />
        <button id="addTaskBtn">Ajouter</button>
    </div>
    <ul id="taskList">
        <!-- Les tâches dynamiques s'afficheront ici -->
    </ul>
</div>