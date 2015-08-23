[Back to home](Home.md)

# Grunt

As much as I would prefer to use the official documentation of Grunt and its plugins, and theoretically the Grunt official documentation should the the first port of call when using and configuring Grunt, but it sucks, so I have had to create my own here.

******

## Relationship between grunt tasks

according to this blog post - <https://medium.com/@preslavrachev/gulp-vs-grunt-why-one-why-the-other-f5d3b398edc4>

> Every task in Grunt is an array of different plugin configurations, that simply get executed one  
> after another, in a strictly independent, and sequential fashion:


********
## The gruntfile

name: `Gruntfile.js`


```js
/**
 * -------------------------------------------------------------------------------
 *  Setting up development specific tasks and production specific tasks,
 * -------------------------------------------------------------------------------
 * see less task config (Ive tested this and it works so far) i.e.
 *
 *   less: {
 *      dev: {
 *       // dev config
 *      },
 *      prod: {
 *       // production server config
 *      }
 *   }
 *
 * calling the specfic tasks
 * grunt.registerTask('deploy', ['less:prod']);
 *
 * ------------------------------------------------------------
 *  Task sub-configurations (e.g. "less:dev" or "less:prod")
 * ------------------------------------------------------------
 * I initially thought that the grunt config objects were like most
 * configurations where directives defined higher up will apply to everything underneath
 * and the same directives, re-defined at a lower level, will override the more global
 * definition due to higher "specificity", but it seems grunt is not that sophisticated
 * and each config needs to be redefined in its entirety
 *
 */
module.exports = function(grunt) {

    grunt.initConfig({

        pkg: grunt.file.readJSON('package.json'),

        /**
         * Note about configuring defining the plugin, config objects
         * The file paths seem to be relative to either, the working directory that grunt is
         * being run from, or the Gruntfile.js itself
         */

        /**
         * define the configuration object for the less task, you would run this task with:
         * 'grunt less:dev' or
         * 'grunt less:prod'
         *
         * --------------------------------------------------------
         * Debugging less source map problems
         * -------------------------------------------------------
         * Sourcemap seems to require 2 things to be right
         * 1. location of sourcemap file
         * 2. where is the browser expecting to find the sourcemap
         * (not sure what config data the browser is listening to regarding sourcemap location)
         * Tip - check in developer tools browser will usually throw an error - with useful info
         *
         * sourceMapFilename - this can be used to determine what the file name is
         * AND the path leading up to it
         * THE PROBLEM IS... that when you prepend a folder to the sourcemap file
         * the prepended folder seems to be inserted into the path that the browser
         * uses to find the sourcemap file
         * ----------------------------------------------------------------------
         * WORKAROUND / HACK - JUST REMOVE ALL PATH FOLDER PREFIXES AND PUT
         * compiled css AND sourcemap files in the root directory
         * -----------------------------------------------------------------
         *
         * for more info see:
         * https://bitbucket.org/MichaelColeman/personal-dev-documentation/wiki/grunt
         *
         */
        less: {
            dev: {
                options: {
                    compress: false,
                    sourceMap: true,
                    sourceMapFilename: "./public/deploy.css.map"
                    // sourceMapBasepath: ""
                    // sourceMapURL: "deploy/main.css.map"
                },
                files: {
                    // compile: destination << source
                    // i.e. frontend.css FROM main.less
                    "./public/deploy.css": "./bower_components/bootstrap/less/bootstrap.less"
                }
            },
            prod: {
                options: {
                    compress: true,
                    sourceMap: false
                },
                files: {
                    // compile: destination << source
                    // i.e. frontend.css FROM main.less
                    "./public/deploy.css": "./bower_components/bootstrap/less/bootstrap.less"
                }
            }
        },

        /**
         * When registering watch task can specify multiple task and also sub tasks
         * e.g. ['concat:js_backend','uglify:backend']
         */
        watch: {
            less: {
                files: ['less/**/*.less'
                    //'index.html',
                ],
                tasks: ['less']
            }
        }

    }); //  grunt.initConfig() end

    // Load grunt plugins
    grunt.loadNpmTasks('grunt-contrib-less');
    grunt.loadNpmTasks('grunt-contrib-watch');

    // Task to be run when deploying to production server
    //
    grunt.registerTask('deploy', ['less:prod']);

    // The task to be executed when we run only grunt in the terminal.
    grunt.registerTask('default', ['watch']);

};
```


***********

## grunt-contrib-less

#### Sourcemap issue

* possibly useful? <http://stackoverflow.com/questions/21743160/how-to-configure-sourcemaps-for-less-using-grunt>
* <http://stackoverflow.com/questions/21172418/how-to-configure-grunt-contrib-less-to-generate-source-maps-compatible-with-chro>


from stackoverflow answer

> It was imporant to update to grunt-contrib-less v0.9.0 It was also important to use  
> "XXX.css.map" not "XXX.map". And it worked after gave a proper sourcebasepath. Further  
> below i will post excerpts from resulting .map files.