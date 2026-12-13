# BiblioFac

## Nom du groupe
Groupe : L3-GI

## Membres et rôles

| Membre | Rôle |
|---|---|
| Assitan Mama DEMBELE | Analyste |
| Adama Konsé DIARRA | Chef de projet |
| Aminata DIARRA | Architecte |
| Mahati DIAWARA | Développeur |
| Aïssata KEBE | Testeur |

Les rôles changent à chaque jalon.

## Description du projet

BiblioFac est un logiciel de gestion pour la bibliothèque de la faculté. Il remplace les fiches papier.

### Ce que le logiciel doit faire
- Les usagers (étudiants et enseignants) peuvent s'inscrire, consulter le catalogue et réserver un ouvrage déjà emprunté.
- Le bibliothécaire enregistre les emprunts et les retours.
- Quand un exemplaire réservé est rendu, l'usager qui a réservé reçoit un e-mail.

### Règles de gestion
- Un ouvrage (livre, revue ou thèse) a un titre, un ISBN ou un numéro, une année. Il peut avoir plusieurs exemplaires, chacun identifié par une cote.
- Un étudiant peut emprunter 3 exemplaires au maximum en même temps, un enseignant 5.
- La durée du prêt est de 14 jours pour un livre et 7 jours pour une revue. Une thèse se consulte sur place seulement.
- En cas de retard, la pénalité est de 100 FCFA par jour.
- Un usager qui a une pénalité impayée ne peut plus emprunter.

### Contraintes
- La recherche doit répondre en moins de 2 secondes.
- Les données personnelles des usagers doivent être protégées.

## Outils utilisés
- Git et GitHub
- VS Code
- draw.io
