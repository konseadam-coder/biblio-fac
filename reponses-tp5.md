# TP5 – Cas d'utilisation
 
Groupe : L3-GI
 
## Exercice 1 : 
 
Le texte de l'exercice n'est pas dans le PDF du cours. Cette réponse est faite pour un distributeur de billets classique. À vérifier avec le texte donné en séance.
 
**Acteurs**
 
| Acteur | Type | Pourquoi |
|---|---|---|
| Client | Principal | Il utilise le distributeur pour avoir de l'argent. |
| Agent de maintenance | Principal | Il recharge le distributeur en billets. |
| Système de la banque | Secondaire | Le distributeur lui demande de vérifier le compte et le code. |
 
Le bouton « Valider » et l'écran ne sont pas des acteurs : ils sont dans le système.
 
**Cas d'utilisation**
 
| Cas | Acteur | Remarque |
|---|---|---|
| Retirer de l'argent | Client | Cas principal |
| Consulter le solde | Client | |
| Changer le code secret | Client | |
| S'authentifier | Client, système de la banque | `include` : toujours exécuté avant un retrait ou une consultation |
| Imprimer un reçu | Client | `extend` de « Retirer de l'argent » [si le client le demande] |
| Recharger le distributeur | Agent de maintenance | |
 
## Exercice 2 :
 
Fichiers : `cas-utilisation.puml` (source) et `cas-utilisation.png` (export).
 
| Élément | Contenu |
|---|---|
| Acteurs | Usager (avec Étudiant et Enseignant en généralisation), Bibliothécaire, Serveur e-mail (acteur secondaire) |
| Cas (10) | S'inscrire, Rechercher un ouvrage, Réserver un ouvrage, S'authentifier, Ajouter un ouvrage, Enregistrer un emprunt, Enregistrer un retour, Enregistrer le paiement d'une pénalité, Calculer une pénalité, Envoyer une notification par e-mail |
| include | Réserver un ouvrage → S'authentifier ; Enregistrer un emprunt → S'authentifier |
| extend | Calculer une pénalité → Enregistrer un retour [si retard] ; Envoyer une notification par e-mail → Enregistrer un retour [si réservé] |
| Généralisation | Étudiant → Usager ; Enseignant → Usager |
 
**Choix à expliquer**
- `include` pour S'authentifier : il est toujours exécuté, et si l'authentification change, on modifie un seul cas.
- `extend` pour la pénalité : un retour sans retard se termine normalement, la pénalité se calcule seulement s'il y a retard. Même logique pour la notification : seulement si l'ouvrage est réservé.
- Le serveur e-mail est un acteur secondaire : le système le sollicite pour envoyer le message.
- Les limites de 3 et 5 emprunts, les durées et les 100 FCFA par jour ne sont pas dans le diagramme. Elles iront dans les fiches textuelles (séance 6), parce que le diagramme dit « quoi », jamais « comment ».
 
## Exercice 3 : 
 
Je n'ai pas le diagramme de l'autre groupe. Voici la liste de vérification, avec les erreurs classiques de la séance.
 
| # | Erreur à chercher | Correction |
|---|---|---|
| 1 | Flèche `extend` dessinée à l'envers | L'extension pointe vers le cas de base |
| 2 | Cas avec un mauvais nom (« Gérer », « Saisir le mot de passe », « Cliquer sur Valider ») | Verbe à l'infinitif + complément, au niveau d'une session |
| 3 | Détail du « comment » dans le diagramme | Le déplacer dans la fiche textuelle |
| 4 | Acteur secondaire oublié (e-mail, paiement) | Ajouter l'acteur à l'extérieur du système |
| 5 | Acteurs reliés entre eux par une association | Seule la généralisation est permise |
| 6 | `include` à la place de `extend` (ou le contraire) | `include` = toujours ; `extend` = sous condition |
| 7 | Abus de include/extend (plus de 3 niveaux) | Simplifier |
 
Pour chaque erreur trouvée, noter : **où** elle est, **pourquoi** c'est faux, **la correction**.
 
