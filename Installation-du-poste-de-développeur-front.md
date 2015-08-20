# Node.js
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Installer la version la plus récente de Node.js à l'adresse suivante: https://nodejs.org/

# Grunt
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grunt est un outil pour la création de tâches automatisée JavaScript.

  
&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install -g grunt-cli
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

    

&nbsp;&nbsp;&nbsp;**Configuration du Gruntfile.js**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

# Jshint
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;JSLint est un outil d'analyse statique du code source JavaScript

&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install -g jshint

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO
    

# Karma
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Karma est un lanceur de tests JavaScript

&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install karma --save-dev

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install karma-jasmine karma-chrome-launcher --save-dev

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

&nbsp;&nbsp;&nbsp;**Configuration de karma.conf.js**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

# Jasmine
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Jasmin est un framework de test javascript

&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install -g jasmine

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO
&nbsp;&nbsp;&nbsp;**Fonctionnement**
         
         describe("nomDeMaFonction()", function() { 
             it("Cas d'utilisation 1", function() {
                 var a = 12;
                 var b = a;
                 var result = nomDeMaFonction(a,b);
                 expect(result).toEqual(17);
             });
             it("Cas d'utilisation 2", function() {
                 var a = b;
                 var b = 3;
                 var result = nomDeMaFonction(a,b);
                 expect(result).toEqual(2);
             });
         };
