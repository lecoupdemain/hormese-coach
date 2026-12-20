# Relier Hormèse à l'app Santé (Apple Watch, Renpho)

Honnêtement : une page web ne peut pas lire Santé directement. On passe par l'app **Raccourcis** (gratuite, déjà sur l'iPhone), qui lit Santé et copie un petit texte que l'appli sait lire. Je n'ai pas pu tester sur un vrai iPhone : si une action porte un autre nom chez toi, cherche son équivalent dans Raccourcis.

## Raccourci « HormeseSync » (à créer une fois)
Dans Raccourcis, nouveau raccourci, nommé exactement `HormeseSync`, avec ces actions :
1. **Rechercher des échantillons Santé** : type *Analyse du sommeil*, début = Aujourd'hui moins 1 jour, trié par date. Filtre : valeur différente de « Éveillé » et « Au lit ».
   Puis **Calculer des statistiques** : Somme de la *durée* (en heures) → variable `sommeil`.
2. **Rechercher des échantillons Santé** : *Fréquence cardiaque au repos*, trier du plus récent, limite 1 → `rhr`.
3. Idem *Variabilité de la fréquence cardiaque*, limite 1 → `hrv` (facultatif).
4. Idem *Poids corporel* (ta balance Renpho l'écrit dans Santé si l'option est activée dans l'app Renpho), limite 1 → `poids`.
5. Idem *Énergie active*, début aujourd'hui, statistique Somme → `actif`.
6. **Texte** : `{"hormese":1,"sleep":[sommeil],"rhr":[rhr],"hrv":[hrv],"weight":[poids],"active":[actif]}` en insérant les variables (arrondis à 1 décimale).
7. **Copier dans le presse-papiers**.
8. **Ouvrir l'URL** : l'adresse de ton site Hormèse (pour revenir dans l'appli).

## Utilisation
Lance le raccourci (ou touche « Lancer le Raccourci » dans Moi), puis, dans l'appli, **Moi > Coller mes données Santé**. iOS te demande d'autoriser le collage : accepte.

Pourquoi coller et pas un lien automatique ? Une appli installée sur l'écran d'accueil a sa propre mémoire, séparée de Safari. Un lien s'ouvrirait dans Safari et n'arriverait pas à l'appli.

## Automatiser le matin
Raccourcis > Automatisation > Personnelle > **Alarme** (quand l'alarme est arrêtée) > Exécuter `HormeseSync`. Désactive « Demander avant d'exécuter ».

## Minuteur de jeûne (facultatif)
Crée un raccourci `HormeseMinuteur` : *Recevoir du texte en entrée* > *Démarrer le minuteur* de [entrée] minutes. Le bouton « Minuteur iPhone » du jeûne le lance et l'iPhone sonne même appli fermée.
