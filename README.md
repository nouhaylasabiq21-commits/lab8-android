# 📱 Lab : Programmation Mobile Android – Threads & AsyncTask

## 📌 Description
Ce lab a pour objectif de comprendre et manipuler les **threads en Android** afin d’éviter les blocages de l’interface utilisateur (UI) et d’exécuter des tâches en arrière-plan.

---

## 🎯 Objectifs

- Comprendre la différence entre **UI Thread** et **Worker Thread**
- Créer un thread avec `Runnable`
- Mettre à jour l’interface avec `View.post(...)` et `Handler`
- Utiliser `AsyncTask` (approche pédagogique) avec progression
- Éviter les erreurs classiques :
  - Blocage de l’UI
  - Mise à jour de l’UI hors thread principal

---
## Demo 

[lab8.webm](https://github.com/user-attachments/assets/e673a746-24cb-41a6-a9a6-771e4ae39eb2)


## 🧠 Concepts clés

### 🔹 UI Thread (Main Thread)
- Responsable de l’affichage et des interactions utilisateur
- Toute opération longue bloque l’interface

### 🔹 Worker Thread
- Permet d’exécuter des tâches longues (réseau, traitement, etc.)
- Ne peut pas modifier directement l’UI

---

## 🛠️ Étapes du Lab

### ✅ Étape 0 – Analyse
Définir ce que l’application doit faire :
- Charger une image ou exécuter une tâche longue
- Afficher une progression
- Mettre à jour l’UI correctement

---

### 🏗️ Étape 1 – Création du projet
- Créer un projet Android (Java)
- Configurer l’activité principale

---

### 🎨 Étape 2 – Interface (XML)
Créer une interface contenant :
- `ImageView`
- `ProgressBar`
- `Button` pour lancer l’action

---

### 🖼️ Étape 3 – Ressources
- Ajouter une image à charger dans `res/drawable`

---

### 💻 Étape 4 – Implémentation Java

#### 🔹 Thread avec Runnable
```java
new Thread(new Runnable() {
    @Override
    public void run() {
        // Tâche longue
    }
}).start();
