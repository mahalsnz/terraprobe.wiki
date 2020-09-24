## Importing and Dumping sets of data to reuse

Once we get a good test suite of data to use (90%) we can dump it out in .json format and have it part of code base. From then it might be best to edit .json file as part of code changes so others can see why changes were made.

### Dumping data

`python manage.py dumpdata --exclude auth.permission --exclude skeleton.document --exclude graphs --exclude contenttypes --exclude skeleton.seasonstartend --indent 2 > skeleton/dumps/latest.json --settings=soil.settings.dev`

### Getting file up an AWS instance

After dumping data on AWS instance run the below on your local machine.

`scp -v -i ~/.ssh/byron_mahals.pem ubuntu@dev.terraprobe.mahal.co.nz:/home/soil/src/soil/brendan20200821.json .`

Best then to commit to source code.

### Importing data

Recreate database (Drop, create)

`sudo -su postgres`

`psql`

`postgres=# drop database soil;`

`postgres=# create database soil;`

Migrate database

`python manage.py migrate`

Import data

`python manage.py loaddata skeleton/dumps/latest.json`

python manage.py dumpdata -e=skeleton.calibration -e=skeleton.probe -e=skeleton.varietyseasontemplate -e=skeleton.variety -e=skeleton.crop -e=skeleton.product -e=skeleton.weatherstation -e=skeleton.season -e=skeleton.criticaldate -e=skeleton.criticaldatetype -e=skeleton.farm -e=skeleton.etreading -e=skeleton.kcreading -e=skeleton.strategy -e=skeleton.strategytype -e=skeleton.reading -e=skeleton.readingtype -e=sessions -e=admin -e=address --exclude skeleton.site --exclude=auth --exclude skeleton.document --exclude graphs --exclude contenttypes --exclude skeleton.seasonstartend --indent 2 > diviners.json --settings=soil.settings.dev
