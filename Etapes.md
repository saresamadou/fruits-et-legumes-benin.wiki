# Création du projet backend

Nous utilisons ici IntellIJ et spring initalizr. (Si vous n'avez pas la version ultimate, vous pouvez utilisez le site https://start.spring.io/)

![image](https://github.com/user-attachments/assets/62b3fa6c-1b70-4385-8383-bb3c46955806)

Ensuite nous choisissons les dépendances nécessaires 

![image](https://github.com/user-attachments/assets/b305667d-f3e9-4ae7-b21b-02fe8ceb58d0)

Puis nous lançons la création du projet.

On se retrouve avec la structure suivante 

![image](https://github.com/user-attachments/assets/49aa9f6a-9a38-41ea-a704-d25e3d79b6be)

Vous pouvez importer le projet comme un projet maven

![image](https://github.com/user-attachments/assets/3b05c0b7-f692-4f33-9832-f9d6d55d6fba)


La première étape est de lancer le tests d'intégration présent pour s'assurer que tout va bien ou de lancer l'application spring boot

![image](https://github.com/user-attachments/assets/ab98b888-8320-4639-b7de-0ca9138496ba)

ou le lancement de l'application 
![image](https://github.com/user-attachments/assets/29910b2b-6595-49df-a643-b692e928d8ed)

Ensuite, nous souhaitons exposer une première api qui permet de lister l'ensemble des fruits. 
Pour commencer, un fruit est décris par son identifiant, son nom.

La première étape serait d'écrire un test d'intégration décrivant notre intention. Ici nous choisissons le suffixe IT pour indiquer qu'on écrit un test d'intégration.

![image](https://github.com/user-attachments/assets/fa6f8f0f-11e0-40c3-9ce3-bc0243e21b91)

Ici on souhaite utiliser AssertJ comme librairie d'assertions à la place de celle fourni par défaut par Junit5. 
Ajoutons cette dépendance dans le pom décrivant les dépendances de notre application.

![image](https://github.com/user-attachments/assets/c1071616-3ffe-48a4-a1ce-bc8dc1f2c976)


