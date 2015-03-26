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

    coverage run --omit='*migrations*' --source='.' manage.py test
    # print report
    coverage report


# Documents for testing and uploading
* [German](https://www.dropbox.com/s/xxe627erki8qsqn/de.zip?dl=0)
* [English](https://www.dropbox.com/s/yif08gj6tyzh890/en.zip?dl=0)