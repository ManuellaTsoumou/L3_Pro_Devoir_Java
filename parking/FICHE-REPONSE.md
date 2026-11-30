# Fiche de réponse - Le parking intelligent

Nom : Manuella 
Prénom : TSOUMOU

Pour chaque erreur trouvée, complétez une ligne :

- **Cat.** : C (compilation), E (exécution) ou L (logique) ;
- **Fichier** et **Ligne** : où se trouve l'erreur dans le code fourni ;
- **Cause** : en une phrase, pourquoi c'est une erreur (et pas seulement ce que vous avez changé) ;
- **Correction** : ce que vous avez modifié.

Catégories : 
Compilation

Main.java l.41 : ajouter static devant afficherBilan, main est static et ne peut appeler que des méthodes static

Main.java l.54 : mettre else à la place du dernier else if, parce que sinon Java croit que la méthode peut finir sans rien renvoyer

Moto.java l.19 : mettre getImmatriculation() à la place de immatriculation, parce que cet attribut est privé dans Vehicule

Voiture.java l.4 : ajouter super(immatriculation);, parce que la classe mère a besoin de l'immatriculation pour se créer

Ticket.java l.11 : mettre double au lieu de int, parce qu'un prix a des centimes

Exécution

Parking.java l.10 : écrire this.places = au lieu de Vehicule[] places =, parce que sinon le tableau n'est jamais rangé dans l'attribut et reste vide 

Parking.java l.65 : mettre < au lieu de <=, parce que le tableau s'arrête à la case 4 et pas à la case 5

Parking.java l.90 : ajouter i++, parce que sinon la boucle tourne à l'infini

Parking.java l.42 : vérifier que la place n'est pas null, parce qu'on ne peut rien faire sur une place vide

Logique

Parking.java l.42 : utiliser .equals() au lieu de ==, parce que == ne compare pas le texte des chaînes

Ticket.java l.6 : ajouter static au compteur, parce qu'il doit être partagé par tous les tickets

Moto.java l.13 : corriger tarifHorraire en tarifHoraire, parce qu'avec la faute la moto ne prend pas son vrai tarif

Vehicule.java l.31 : écrire (minutes + 59) / 60, parce qu'une heure commencée doit être payée en entier

Vehicule.java l.33 : tester le forfait de 6 h en premier, parce que sinon on n'y arrive jamais

Main.java l.32 : mettre i <= 6, parce qu'il faut 6 voitures pour voir que la dernière est refusée