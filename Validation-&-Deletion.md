# 📝 [US-06] : Marquage comme terminé et suppression d'une tâche

| Métadonnées Agile | Détails |
| :--- | :--- |
| **Responsable** | Abada Zine Eddine Ahmed (`@zineeddineab`) |
| **Module associé** | [[Module 3 - JavaScript Logic]] |
| **Priorité** | Haute |
| **Statut** | ✅ Terminé |
| **Commit GitHub** | [Commit gestion d'état et suppression](https://github.com/zineeddineab/To-do-list/commits/main) |

---

## 1. Description
> **En tant qu'** utilisateur organisant ma journée,  
> **Je veux** cliquer sur une tâche pour la rayer ou cliquer sur le bouton de suppression,  
> **Afin de** suivre mon avancement et nettoyer ma liste.

## 2. Critères d'acceptation
* [x] Le clic sur le texte bascule la classe CSS `.completed` (`classList.toggle`).
* [x] Le clic sur le bouton `❌` supprime uniquement l'élément parent (`removeChild`) sans déclencher le clic de validation (`e.stopPropagation()`).

## 3. Validation & Tests
* **Vérification :** [Aller au Test US-06](Tests#test-us-06)