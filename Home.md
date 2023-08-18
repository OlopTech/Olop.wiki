# Bienvenue sur le wiki d'Olop !
--> Do you understand French ? If not, [check our list of languages](https://github.com/SuperAtraction/Olop/wiki/Languages).

### /!\ _La syntaxe des .app n'est pas complète ! La syntaxe peut encore changer, car Olop est en Alpha_ /!\

Ici, vous allez apprendre à installer Olop et créer votre application !
## Sommaire
- [Créer son application Olop](#créer-son-application-olop)
  - [Le .app](#le-app)
    - [Exemple de .app](#exemple-de-app)
    - [L'O-LINK](#lo-link)
    - [Le système de mises à jour]()
    )

# Créer son application Olop
Pour cela, vous aurez besoin **d'un site web** OU **D'un serveur, tant que vous avez un dossier** (1 Mo minimum, 10 Mo recommendés) et **de votre application HTML**.
## Le .app
Un .app devra respecter cette syntaxe :  
~~~TEXT
1  NOM
2  VERSION
3  O-LINK
4  DÉVELOPPEUR
5  TYPE
6  OS
7+ DESCRIPTION
~~~
1: Le nom (Example : "Mon application")  
2: La version(En chiffre point chiffre, autant de points que vous voulez. Examples : **"1.0.0"**, mais on peut aussi faire : **"0.0.0.0.0.1"** (Enfin tous ces zéros sont inutiles...))  
3: L'[O-LINK]() (C'est le lien pour les mises à jour, on apprendra a en faire un après)  
4: Le développeur (Example : "SuperAtraction")  
5: Le type _(Non pris en charge pour le moment)_  
6: L'OS _(Non pris en charge pour le moment)_  
7: Le 7 et les lignes après la 7ème est la description (Exemple : "C'est mon appli"). De plus, la description doit contenir des [caractères HTML](https://www.supportduweb.com/convertisseur-caracteres-speciaux-html-accents-htmlentities-acute-grave-utf8-iso.html).

## Exemple de .app

~~~TEXT
1  Mon appli
2  1.0.0
3  https://exemple.com/O-LINK/
4  SuperAtraction
5  HTML
6  -
7  C'est l'application "Mon appli", quii dit juste bonjour (Enfin ce n'est qu'un test...).
~~~

## L'O-LINK
L'O-LINK est le lien de téléchargement & de mises à jour.  
Pour cela, 