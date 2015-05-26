# Script for running neonion

If you ever need a script to run neonion, here it is:

    #!/bin/bash
    # Running neonion is fun

    sudo /etc/init.d/elasticsearch start
    sudo /etc/init.d/tomcat7 start

    killall python
    source venv2.7/bin/activate

    cd annotator-store
    python run.py &
    cd ../neonion-internal
    python manage.py runserver 0.0.0.0:8000

The script should be placed be in the parent folder of `neonion-internal`!

Run all tests with coverage.py:

    coverage run --omit='*migrations*,settings*,wsgi_*' --source='.' manage.py test
    # print report
    coverage report


# Documents for testing and uploading
* [German](https://www.dropbox.com/s/xxe627erki8qsqn/de.zip?dl=0)
* [English](https://www.dropbox.com/s/yif08gj6tyzh890/en.zip?dl=0)

# Test in AngularJS with Karma and Jasmin

[Karma](http://karma-runner.github.io/0.12/intro/installation.html) is used for executed the tests, that means running the tests in your browser (chrome) and display the results on the command line. For installing Karma you need [node.js](https://nodejs.org/) and the node package manager ([npm](https://www.npmjs.com/package/karma)).

The tests are written with [Jasmine](https://github.com/karma-runner/karma-jasmine). Have a look at the [documentation](http://jasmine.github.io/) for Jasmine for more details.

Start the test inside the `neonion-internal` folder with:

    $ karma start karma.conf.js

_Versions for karma and jasmine are coming soon._

Karma is running with node in versions `0.8.x` or `0.10.x` it is useful to install the node version manager ([nvm](https://github.com/creationix/nvm)) to install multiple versions of node if necessary.