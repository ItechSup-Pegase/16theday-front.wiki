# Node.js
Installer la version la plus récente de Node.js à l'adresse suivante: https://nodejs.org/

# Grunt
Grunt est un outil pour la création de tâches automatisée JavaScript.

* Installation

npm install -g grunt-cli
TODO

* Configuration du Gruntfile.js

TODO

# Jshint
JSLint est un outil d'analyse statique du code source JavaScript

* Installation

TODO

# Karma
Karma est un lanceur de tests JavaScript

* Installation

npm install karma --save-dev

npm install karma-jasmine karma-chrome-launcher --save-dev

TODO

* Configuration de karma.conf.js

TODO

# Jasmine
Jasmin est un framework de test javascript
* Installation

npm install -g jasmine

TODO

* Fonctionnement
         
         require (monFichierjs.js);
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
