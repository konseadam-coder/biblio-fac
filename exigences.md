# Exigences de BiblioFac

Groupe : L3-GI
Jalon 1 du projet : TD4

---

## Exercice 1 : Corriger 6 exigences mal rédigées

| # | Mal écrite | Problème | Bien écrite |
|---|---|---|---|
| 1 | Le système doit être rapide. | Non mesurable : on ne sait pas ce que veut dire « rapide ». | Le système doit afficher les résultats de recherche en moins de 2 secondes pour 95 % des requêtes. |
| 2 | L'interface sera conviviale. | Vague : « convivial » ne peut pas être testé. | Un nouvel usager doit pouvoir réserver un ouvrage en moins de 3 minutes sans aide. |
| 3 | Gérer les usagers. | Trop général : on ne sait pas quelles actions. | Le bibliothécaire doit pouvoir créer, modifier et désactiver un compte usager. |
| 4 | Le système sera sécurisé et rapide. | Deux exigences dans une seule phrase. | À séparer : **EX-08** Le système doit stocker les mots de passe sous forme hachée. **EX-07** Le système doit répondre à une recherche en moins de 2 secondes. |
| 5 | Le système doit gérer les pénalités. | Trop général : pas de règle précise. | Le système doit calculer une pénalité de 100 FCFA par jour de retard et refuser tout nouvel emprunt à un usager qui a une pénalité impayée. |
| 6 | Le système doit prévenir l'usager rapidement. | « Rapidement » n'est pas mesurable, et on ne dit pas qui, ni quand. | Le système doit envoyer un e-mail à l'usager qui a réservé un ouvrage, moins d'1 minute après le retour de l'exemplaire. |

---

## Exercice 2 : 10 exigences (6 EF + 4 ENF)

### Exigences fonctionnelles (EF)

| ID | Exigence | Priorité MoSCoW |
|---|---|---|
| EX-01 | Le système doit permettre à un étudiant ou à un enseignant de s'inscrire en donnant son nom, son e-mail, son mot de passe et son statut. | **Must** |
| EX-02 | Le système doit permettre à un usager de rechercher un ouvrage par titre, par ISBN (ou numéro) ou par année. | **Must** |
| EX-03 | Le bibliothécaire doit pouvoir enregistrer un emprunt seulement si l'exemplaire est disponible et si l'usager n'a pas atteint sa limite (3 exemplaires pour un étudiant, 5 pour un enseignant). | **Must** |
| EX-04 | Le bibliothécaire doit pouvoir enregistrer le retour d'un exemplaire, qui redevient alors disponible. | **Must** |
| EX-05 | Le système doit calculer une pénalité de 100 FCFA par jour de retard et refuser tout nouvel emprunt à un usager qui a une pénalité impayée. | **Should** |
| EX-06 | Le système doit permettre à un usager de réserver un ouvrage dont tous les exemplaires sont empruntés. | **Should** |

### Exigences non fonctionnelles (ENF)

| ID | Catégorie | Exigence | Priorité MoSCoW |
|---|---|---|---|
| EX-07 | Performance | Le système doit afficher les résultats de recherche en moins de 2 secondes pour 95 % des requêtes. | **Must** |
| EX-08 | Sécurité | Le système doit stocker les mots de passe des usagers sous forme hachée (jamais en clair). | **Must** |
| EX-09 | Ergonomie | Un nouvel usager doit pouvoir réserver un ouvrage en moins de 3 minutes sans aide. | **Could** |
| EX-10 | Sécurité / légal | Les données personnelles d'un usager doivent être visibles seulement par cet usager et par le bibliothécaire. | **Must** |

### Hors périmètre (Won't) pour cette version
- Paiement des pénalités en ligne.
- Application mobile (Could pour une version future).

---

## Exercice 3 : Traçabilité et plan du SRS

### Besoins métier utilisés
- **BM-1** : remplacer les fiches papier par un logiciel
- **BM-2** : faire respecter les règles de prêt (limites, durées)
- **BM-3** : permettre de réserver un ouvrage déjà emprunté
- **BM-4** : retrouver rapidement un ouvrage
- **BM-5** : protéger les données personnelles
- **BM-6** : réduire les retards

### Matrice de traçabilité (partielle)

| Exigence | Besoin métier | Cas d'utilisation | Classe(s) | Test |
|---|---|---|---|---|
| EX-01 Inscription | BM-1 | UC-S'inscrire | Usager | T-01 |
| EX-02 Recherche | BM-4 | UC-Rechercher | Catalogue, Ouvrage | T-02 |
| EX-03 Emprunt | BM-2 | UC-Emprunter | Emprunt, Exemplaire, Usager | T-03, T-04 |
| EX-04 Retour | BM-1 | UC-Retourner | Emprunt, Exemplaire | T-05 |
| EX-05 Pénalité | BM-6 | UC-Retourner | Pénalité, Usager | T-06 |
| EX-06 Réservation | BM-3 | UC-Réserver | Réservation, Ouvrage | T-07 |
| EX-07 Recherche < 2 s | BM-4 | UC-Rechercher | Catalogue | T-08 (test de charge) |
| EX-08 Mot de passe haché | BM-5 | UC-S'inscrire | Usager | T-09 |

Avec cette matrice, si une exigence change (par exemple la limite de 3 prêts), on sait quels cas d'utilisation, classes et tests il faut réviser.

### Plan du SRS (cahier des charges)

1. **Introduction**
   - 1.1 Objectif du document
   - 1.2 Périmètre de BiblioFac
   - 1.3 Définitions (ouvrage, exemplaire, cote, usager, pénalité)
   - 1.4 Références
2. **Description générale**
   - 2.1 Perspective du produit (remplace les fiches papier de la bibliothèque)
   - 2.2 Utilisateurs : usager (étudiant, enseignant), bibliothécaire
   - 2.3 Contraintes
   - 2.4 Hypothèses
3. **Exigences fonctionnelles**
   - EX-01 à EX-06 et les cas d'utilisation
4. **Exigences non fonctionnelles**
   - Performance, sécurité, ergonomie (EX-07 à EX-10)
5. **Interfaces externes**
   - Interface utilisateur (web), envoi d'e-mails, base de données
6. **Annexes**
   - Glossaire, maquettes d'écrans, matrice de traçabilité
