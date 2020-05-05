## Importing and Dumping sets of data to reuse

Once we get a good test suite of data to use (90%) we can dump it out in .json format and have it part of code base. From then it might be best to edit .json file as part of code changes so others can see why changes were made.

### Dumping data

`python manage.py dumpdata --exclude auth.permission --exclude document --exclude graphs --exclude contenttypes --exclude skeleton.seasonstartend --indent 2 > skeleton/dumps/latest.json`

### Getting file up an AWS instance

After dumping data on AWS instance run the below on your local machine.

`scp -v -i ~/.ssh/fruition.pem ec2-user@54.66.215.2:/home/ec2-user/dev/soil/brendan20200506.json .`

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
