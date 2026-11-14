# 📝 [US-05] : Ajout dynamique d'une tâche via JavaScript

| Métadonnées Agile | Détails |
| :--- | :--- |
| **Responsable** | Abada Zine Eddine Ahmed (`@zineeddineab`) |
| **Module associé** | [[Module 3 - JavaScript Logic]] |
| **Priorité** | Haute |
| **Statut** | ✅ Terminé |
| **Commit GitHub** | [Commit d'implémentation JS](https://github.com/zineeddineab/To-do-list/commits/main) |

---

## 1. Description
> **En tant qu'** utilisateur de la To-Do List,  
> **Je veux** pouvoir saisir un texte et appuyer sur "Ajouter" ou la touche `Entrée`,  
> **Afin de** voir ma nouvelle tâche apparaître instantanément dans la liste sans recharger la page.

## 2. Critères d'acceptation
* [x] Empêcher l'ajout d'une tâche vide (`.trim() === ''`).
* [x] Créer dynamiquement un élément `<li>` dans le DOM.
* [x] Vider automatiquement le champ `<input>` après l'ajout.

## 3. Validation & Tests
* **Vérification :** [Aller au Test US-05](Tests#test-us-05)