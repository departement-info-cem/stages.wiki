Ceci est la page d'accueil pour les profs s'occupant des stages ou pour les professeurs souhaitant s'y impliquer.

Le but est de regrouper les informations importantes sur les tâches à réaliser.

# Tâches permanentes

Certaines tâches peuvent arriver n'importe quand dans l'année. C'est cette section.

## Répondre aux demandes et contacts d'entreprises

Si une entreprise nous contacte, nous allons :
1. répondre à leur courriel 
  - en indiquant l'adresse du site https://info.cegepmontpetit.ca/stages/
  - en proposant une rencontre ou un appel pour répondre à leur question
  - si on est dans la bonne période, prendre leur offre de stage et la communiquer aux étudiants
2. noter le nom de leur entreprise dans le fichier entreprise de la campagne de stage actuelle

## Un étudiant mentionne qu'il s'est trouvé un stage

Si un étudiant mentionne qu'il s'est trouvé un stage:
1. On lui demande le courriel de son contact dans l'entreprise / organisme
2. On envoie le courriel suivant au contact: 
```
TITRE: Possibilité de stage pour PRENOM NOM
COURRIEL:
Bonjour M. XXX,
 
Je vous contacte concernant un stage potentiel en informatique pour YYY. Nous avons besoin de valider quelques informations pour confirmer que le stage est admissible dans le cadre de notre programme :
1 Une description rapide du mandat / tâches que YYY réalisera dans le stage
2 Votre accord pour les dates de stage qui vont du 4 mars 2024 au 10 mai 2024 (au minimum)
3 Est-ce qu’il sera supervisé par un employé qualifié en informatique (formation ou expérience de travail)?
4 Est-ce que votre entreprise possède un bureau physique dans le grand Montréal?
 
Merci d’avance pour vos réponses,
 
Joris Deguet
 
```
3. On note "auto stage potentiel" dans le fichier des étudiants
4. Relance toutes les semaines jusqu'à réponse
4. Quand on obtient les réponses:
  - si toutes les réponses sont ok, 
    - on note autostage confirmée
    - on répond à l'entreprise
```
Bonjour,

Merci tout est beau pour nous. Nous vous recontacterons en janvier pour produire la convention de stage.

Est-ce que vous seriez intéressés par d'autres stagiaires en programmation ou en réseautique / TI?

Merci,

Joris pour les stages
```
    - on attend jusque janvier pour la convention

# Hiver précédent le stage

## Constitution de la liste de stagiaires potentiels

Un des coordo doit prendre contact avec l'API responsable du programme (Chantal Beaudouin) pour constituer la liste des stagiaires potentiels. 

On la met dans un fichier Excel dans le dossier de la cohorte dans le Teams des stages

## Rencontre avec les étudiants

Nous rencontrons les étudiants en général après les examens de fin mai et avant les vacances.

Le but est de les encourager à se chercher un stage d'été et aussi à commencer à discuter avec leurs proches pour annoncer qu'ils chercheront un stage pour l'hiver.

# Automne précédent le stage

Le plus gros du travail se fait ici, on va dire dans le 80%. Il s'agit de trouver un stage par étudiant. On appelle ça l'assignation.

## 

# Hiver du stage

## Préparation des conventions de stage

1. Nous envoyons un formulaire Google Forms avec les questions pour chacune des informations de la convention de stage
2. Relancer toutes les semaines quand les infos n'arrivent pas [script convention](https://github.com/departement-info-cem/scripts-stages/blob/main/gen-convention.py)
3. Un script Python permet de générer les documents Word automatiquement avec les signatures du coordonnateur et du directeur adjoint
4. Nous faisons signer les conventions par les étudiants par message sur Teams
5. On envoie les conventions aux entreprises
6. Relance jusqu'à obtenir les signatures

## Préparation des dossiers de suivi de stages

1. Préparation des dossiers avec le [script dossiers](https://github.com/departement-info-cem/scripts-stages/blob/main/gen-folder.py)
2. On les dépose dans le bon dossier sur Teams
3. On partage avec
