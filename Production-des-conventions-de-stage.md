Cette page explique les différentes étapes pour le prof coordo.

# Pré-requis

- avoir l'assignation des stagiaires aux profs superviseurs voir TODO:LIEN
- avoir les contacts courriels pour chaque stagiaire placé

# Résumé des étapes

1. Envoi d'un formulaire pour collecter les info
2. Collecte du CSV
3. Production des conventions non signées
4. Signature étudiant
5. Signature entreprise
6. Partage et archivage

## Envoi du formulaire

Pour chaque contact en entreprise on envoie:

```
Bonjour et bonne année,
 
Vous avez choisi un de nos étudiants pour effectuer un stage chez vous. Nous vous en remercions.

Nous rédigeons actuellement les conventions de stage pour votre stagiaire d’Édouard-Montpetit, voici les étapes principales :

1. Nous collectons l’information auprès de vous avec le formulaire suivant : 
  • Merci de remplir le formulaire pour chaque étudiant faisant son stage chez vous
  • Si vous avez des questions, écrivez-nous à stages-info@cegepmontpetit.ca avant de remplir le formulaire
  • https://forms.gle/QGxfCYqHjmyNywkY8
2. Nous produisons un document Word avec ces informations, la convention de stage
3. Les représentants du CÉGEP le signe (mon directeur et moi-même)
4. Nous obtenons l’accord et la signature de l’étudiant
5. Nous vous enverrons le document avec toutes les signatures mentionnées, qu’il vous faudra alors signer à votre tour et nous retourner.
 
Merci de remplir rapidement le formulaire pour que nous puissions procéder,
 
Pierre-Olivier Brillant pour la coordination de stages
```

## Collecte du CSV

Une fois par semaine, aller chercher le CSV sur le compte Google des stages 

## Production des conventions

1. Aller chercher la dernière version clonée du repo scripts-stage
2. Mettre à jour les 2 gabarits de convention avec ou sans salaire: 
   - mettre à jour les dates 20XX et autres logos ...
   - mettre à jour la signature du Directeur adjoint et du coordo si changés
3. Rouler le script [script convention](https://github.com/departement-info-cem/scripts-stages/blob/main/gen-convention.py)
4. Les conventions se retrouvent alors dans le dossier `conventions`

## Signature étudiant

Pour chaque étudiant:

1. Partir une conversation Teams avec (pourrait être MIO)
2. Texte à copier:

```
Bonjour bonjour,
 
Voici ta convention de stage pour signature. Prends le temps de la lire et assure toi que les informations sont correctes. N'hésite pas à poser tes questions. Quand tout est beau, il faut que tu nous fournisses ta signature dans une image, soit en la scannant soit en la prenant en photo (assure toi d'avoir une luminosité intéressante et de mettre le morceau de papier bien plat).
 
Quand tu nous envoies cette image, cela signifie que tu signes ta convention. Nous enverrons ensuite la convention pour la signature finale à l'entreprise.
```

3. Placer la convention signée dans un dossier sur le Teams > Supervision HXX > conventions-signées-etudiant
4. Si tous les stagiaires de l'entreprise ont signé la convention, envoyer les conventions à l'entreprise

## Signature entreprise

1. Envoyer courriel entreprise avec les conventions de leurs stagiaires:

```
TITRE : Convention de stage pour signature
Bonjour,
 
Voici la convention de stage pour signature. Merci de nous faire parvenir un exemplaire signé pour que nous puissions la fournir à l’étudiant.
 
Pierre-Olivier
```

2. Relancer jusqu'à obtention de la convention signée
3. Placer dans autre dossier dans Teams > Supervision HXX > conventions-completes

## Partage archivage

1. Placer la convention dans le dossier de suivi pour l'étudiant
2. Quand toutes les conventions sont complètes, envoyer un gros ZIP au directeur adjoint.

