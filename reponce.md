TP5 – Réponses aux questions théoriques
Partie 2 – Connexion à MySQL avec PDO
Question 1 – Provoquer des erreurs volontairement
- Mot de passe incorrect (abc) : une erreur SQLSTATE[HY000] [1045] Access denied for user apparaît. Cela signifie que l'accès à MySQL est refusé.
- Nom de base incorrect : une erreur SQLSTATE[HY000] [1049] Unknown database apparaît. Cela signifie que la base de données n'existe pas.
- Port incorrect (3307) : une erreur SQLSTATE[HY000] [2002] Connection refused apparaît. Cela signifie que la connexion au serveur MySQL est impossible.
Partie 3 – Insertion via un formulaire
Question 2 – Pourquoi utiliser une requête préparée ?

Une requête préparée protège contre les injections SQL et les problèmes liés aux caractères spéciaux.
- Si le nom est O'Brien, la requête préparée traite correctement l'apostrophe.
- Si un utilisateur saisit du code SQL malveillant, celui-ci est traité comme une simple donnée et non comme une commande SQL.
Question 3 – Que se passerait-il si on affichait directement la liste sans redirection, puis que l'utilisateur appuyait sur F5 ?

Le formulaire serait envoyé une deuxième fois et le même étudiant pourrait être ajouté plusieurs fois. Cela peut provoquer un doublon.

La solution est le principe Post / Redirect / Get (PRG), qui permet de rediriger l'utilisateur après l'insertion.
Partie 5 – Bonus
Question 4 – Quelle est la différence entre bindParam() et bindValue() ?
- bindParam() : lie une variable par référence. Sa valeur est évaluée au moment de l'exécution (execute()).
- bindValue() : lie directement une valeur au moment de l'association.
Exemple de différence : si on modifie la variable après bindParam(), la nouvelle valeur sera utilisée lors de execute(). Avec bindValue(), c'est l'ancienne valeur qui sera utilisée.