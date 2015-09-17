# Node.js
Installer la version la plus récente de Node.js à l'adresse suivante: https://nodejs.org/

# Grunt
Grunt est un outil pour la création de tâches automatisée JavaScript.

  
&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install -g grunt-cli

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A la racine du projet créer un fichier package.json

    {
      "name": "hourglass",
      "version": "0.1.0",
      "devDependencies": {
         "grunt": "^0.4.5",
         "grunt-contrib-concat": "^0.5.1",
         "grunt-contrib-jshint": "^0.11.2",
         "grunt-contrib-uglify": "^0.9.2",
         "grunt-contrib-watch": "^0.6.1"
      }
    }


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dans l'invite de commande, en vous plaçant à la racine du projet, faire un: npm install    

&nbsp;&nbsp;&nbsp;**Configuration du Gruntfile.js**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A la racine du projet créer un fichier Gruntfile.js



    module.exports = function(grunt) {

      grunt.loadNpmTasks('grunt-contrib-concat');
      grunt.loadNpmTasks('grunt-contrib-uglify');
      grunt.loadNpmTasks('grunt-contrib-watch');
      grunt.loadNpmTasks('grunt-contrib-jshint');

      var jsSrc = ['src/**/*.js'];
      var jsDist = 'dist/built.js';


     grunt.initConfig({
    jshint: {
      files: ['Gruntfile.js', 'src/**/*.js', 'test/**/*.js'],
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
        files: 'src/**/*.js',
        tasks: ['jshint','concat','uglify']
      }
    }
     });

     grunt.registerTask('default', ['jshint','concat','uglify','watch']);
       };


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dans l'invite de commande, en vous plaçant à la racine du projet, faire un: npm install    


# Jshint
JSLint est un outil d'analyse statique du code source JavaScript  

# Karma
Karma est un lanceur de tests JavaScript

&nbsp;&nbsp;&nbsp;**Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install karma --save-dev

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;npm install karma-jasmine karma-chrome-launcher --save-dev

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

&nbsp;&nbsp;&nbsp;**Configuration de karma.conf.js**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TODO

# Jasmine
Jasmin est un framework de test javascript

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
