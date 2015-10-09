
Installer GIT au préalable : https://git-scm.com/

# Node.js
Installer la version la plus récente de Node.js à l'adresse suivante: https://nodejs.org/

Vérifier que votre variable d'environnement PATH pointe vers le repertoire de node.js : Panneau de configuration/Système/Paramètres système avancés/ Variables d'environnement
Vérifier également que votre variable d'environnement PATH pointe vers le repertoire de GIT

# Organisation du répertoire

build (créer dossier vide) [Répertoire pour code compilé]

src (créer dossier vide) [répertoire pour dev]

src/style (créer dossier vide dans src) 

test (créer dossier vide) [répertoire pour rédiger les tests jamines]

style.less vide dans le dossier src/style

Gruntfile.js (créer fichier vide)

package.json (créer fichier vide)

karma.conf.js (créer fichier vide)


# Grunt
Grunt est un outil pour la création de tâches automatisée JavaScript.

  
&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A la racine du projet créer un fichier package.json

    {
      "name": "hourglass",
      "version": "0.1.0",
      "devDependencies": {
         "grunt": "^0.4.5",
         "grunt-contrib-concat": "^0.5.1",
         "grunt-contrib-jshint": "^0.11.2",
         "grunt-contrib-uglify": "^0.9.2",
         "grunt-contrib-watch": "^0.6.1",
         "grunt-contrib-less": "^1.0.1",
         "karma-script-launcher": "~0.1.0",
         "karma-chrome-launcher": "~0.1.2",
         "karma-firefox-launcher": "~0.1.3",
         "karma-ie-launcher": "~0.1",
         "karma-jasmine": "~0.1.5",
         "karma": "~0.10.9",
         "karma-story-reporter": "~0.2.2",
         "grunt-karma": "~0.6.2",
         "grunt-cli": "~0.1.13"
      }
    }


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dans l'invite de commande, en vous plaçant à la racine du projet, faire un: 

        npm install    

&nbsp;&nbsp;&nbsp;**Configuration du Gruntfile.js**

Lancer la commande 

        npm install -g grunt-cli

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A la racine du projet créer un fichier Gruntfile.js



     module.exports = function(grunt) {

    grunt.loadNpmTasks('grunt-contrib-concat');
    grunt.loadNpmTasks('grunt-contrib-less');
    grunt.loadNpmTasks('grunt-contrib-uglify');
    grunt.loadNpmTasks('grunt-contrib-watch');
    grunt.loadNpmTasks('grunt-contrib-jshint');
    grunt.loadNpmTasks('grunt-karma');

    var jsSrc = ['src/**/*.js'];
    var jsDist = 'build/built.js';
    var testFiles = ['test/**/*.js', 'test/*.js'];
    var allFiles = ['Gruntfile.js', 'src/**/*.js', 'src/*.js'];

    // Configuration de Grunt
    grunt.initConfig({
      pkg: grunt.file.readJSON('package.json'),
      jshint: {
        files: allFiles,
      },
      less: {
        development: {
          files: {
            "build/style/style.css": "src/style/style.less"
          }
        }
      },
      concat: {
        options: {
          separator: ';',
        },
        compile: { // On renomme vu qu'on n'a pas de mode dev/dist. Dist étant une autre tâche : uglify
          src: jsSrc, // Vu qu'on doit l'utiliser deux fois, autant en faire une variable.
          dest: jsDist // Il existe des hacks plus intéressants mais ce n'est pas le sujet du post.
        }
      },
      uglify: {
        options: {
          separator: ';',
        },
        compile: {
          src: jsSrc,
          dest: jsDist
        }
      },
      watch: {
        scripts: {
          files: allFiles,
          tasks: ['jshint','concat','uglify']
        },
        tests: {
          files: testFiles,
          tasks: ['karma', ]
        },
        css: {
          files: '**/*.less',
          tasks: ['less']
        }
      },
      karma: {
        unit: {
            configFile: 'karma.conf.js',
            singleRun: true
        }
      }
    });

    grunt.registerTask('default', ['jshint','concat','uglify', 'karma', 'less', 'watch']);
    };
# Jshint
JSLint est un outil d'analyse statique du code source JavaScript  

# Karma
Karma est un lanceur de tests JavaScript

&nbsp;&nbsp;&nbsp;**Configuration de karma.conf.js**


     module.exports = function (config) {
      config.set({
    basePath : './',

    // Fix for "JASMINE is not supported anymore" warning
    frameworks : ["jasmine"],

    files : [
      'test/*.js'
    ],

    autoWatch : true,

    browsers : ['Chrome'],

    junitReporter : {
      suite      : 'unit'
      //...
    }
      });
    }

# Jasmine
Jasmin est un framework de test javascript

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire une fichier.js dans le dossier test en suivant le model suivant
&nbsp;&nbsp;&nbsp;**Fonctionnement**
         
         describe("nomDeMaFonction()", function() { 
             it("Cas d'utilisation 1", function() {
                 var a = 12;
                 expect(a).toEqual(12);
             });
             //Cas d'erreur à corriger
             it("Cas d'utilisation 2", function() {
                 var b = 3;
                 expect(b).toEqual(2);
             });
         });



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dans l'invite de commande, en vous plaçant à la racine du projet, faire un: 
       
        grunt --force

# LESS
LESS est un langage dynamique de génération de feuilles de style

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire dans le fichier style.less
         
		@black: #000;
		body{
			font: @black;  
		}  


Le résultat est écrit dans le fichier style.css dean build/style.

PS: "karma-sauce-launcher": "~0.1.8", phantomJS; Créer des dossiers /js; proposer Firefox ou chrome; Laisser variable path par default?