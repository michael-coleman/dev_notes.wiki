[Back to home](Home.md)

# Grunt

As much as I would prefer to use the official documentation of Grunt and its plugins, and theoretically the Grunt official documentation should the the first port of call when using and configuring Grunt, but it sucks, so I have had to create my own here.

********
## Sample gruntfile

```js
/**
 * Regarding setting up development specific tasks and production specific tasks, see:
 * http://stackoverflow.com/questions/13800205/alternate-grunt-js-tasks-for-dev-prod-environments
 * e.g.
 * // on the dev server, only concat
 * grunt.registerTask('default', ['concat']);
 * // on production, concat and minify
 * grunt.registerTask('prod', ['concat', 'min']);
 *
 * You can setup finer grain targets per task as well:
 *
 * grunt.initConfig({
 *   min: {
 *      dev: {
 *       // dev server minify config
 *      },
 *      prod: {
 *       // production server minify config
 *      }
 *   }
 * });
 *    grunt.registerTask('default', ['min:dev']);
 *    grunt.registerTask('prod', ['min:prod']);
 *
 */

module.exports = function(grunt) {

    /**
     * Here we define the configuration for each of the tasks. The configuration
     * object for a task lives as a property on the grunt configuration object,
     */
    grunt.initConfig({

        less: {

            development: {
                options: {
                    compress: true,
                    sourceMap: true,
                    /** 
                     * --------------------------------------------------------
                     * Debugging source map problems
                     * -------------------------------------------------------
                     *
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
                     */  
                    sourceMapFilename: "deploy.css.map"
                    // sourceMapBasepath: ""
                    // sourceMapURL: "deploy/main.css.map"
                },
                files: {
                    // compile: destination << source
                    // i.e. frontend.css FROM main.less
                    "deploy.css" :"./less/main.less"
                }
            }
        },

        markdown: {
            all: {
                files: [
                    {
                        expand: true,
                        // These are the .md files which will be converted to HTML
                        src: 'markdown/*.md',
                        dest: '',
                        ext: '.html'
                    }
                ]
            },
            options: {
                template: 'markdown/template/template.html'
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
            },
            js: {
                files: [
                    // watched files
                    './custom/javascript/**/*.js'
                ],
                tasks: ['concat']
            },
            markdown: {
                files: ['markdown/**/*.*'],
                tasks: ['markdown']
            }

        }

    }); //  grunt.initConfig() end

    // Load grunt plugins
    grunt.loadNpmTasks('grunt-contrib-less');
    grunt.loadNpmTasks('grunt-contrib-concat');
    grunt.loadNpmTasks('grunt-contrib-watch');
    grunt.loadNpmTasks('grunt-markdown');

    // Register our own custom task alias.
    grunt.registerTask('build', ['concat','less']);
    // The task "default" is the one that will be executed when we run only grunt in the terminal.
    grunt.registerTask('default', ['watch']);

};
```


***********

## grunt-contrib-less

#### Sourcemap issue

* possibly useful? <http://stackoverflow.com/questions/21743160/how-to-configure-sourcemaps-for-less-using-grunt>

from stackoverflow answer

> It was imporant to update to grunt-contrib-less v0.9.0 It was also important to use  
> "XXX.css.map" not "XXX.map". And it worked after gave a proper sourcebasepath. Further  
> below i will post excerpts from resulting .map files.