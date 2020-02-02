### Hortplus

Rainfall for a Reading can be retrieved via Hortplus's metwatch.nz service. Fruition has an account with Hortplus that allows a serial key to be used to access many weatherstations horticultural data. (see attached [Hortplus](https://drive.google.com/open?id=0B4JKH_NfNSKxMXVpd04zalV6QmlVWkpJZ2xRbXduRnNNUzY0) documentation). For Rainfall the process works as below.

### Weather Stations

Each Farm can have one Weather Station attached to it. A Weather Station has a name (Puketapu) and a code (PKT) and can be assigned to a region (Hawkes Bay).

### Getting Rainfall for a Period of Time

Fruition takes soil readings for a particular date, and this date can be any number of days from the previous reading date. This means for any soil reading we need to calculate the amount of days between that reading and the previous reading and total up the amount of rain for each day.

#### An example:

A Site has a new soil reading added on 2019-10-04. This Site's Farm has the Weather Station Puketapu assigned to it. The Site's previous soil reading was on 2019-09-25. This means we want to calculate the amount of rain from 2019-09-26 to 2019-10-04. This gives us:
* a **startdate** of 2019-09-26 _(2019-09-25 plus 1)_
* a **period** of 8 days _((2019-10-04 - 2019-09-25) minus 1)_
* a **stations** of PKT
* a **interval** of D
* a **metvars** of RN_T

This gives the request to metwatch of:

https://hortplus.metwatch.nz/index.php?pageID=wxn_wget_post&serial=***&period=8&startdate=2019-9-26&format=csv&interval=D&stations=PKT&metvars=RN_T

The output from metwatch gives us:

`"Station Id","Start Date","Stop Date","Rain Total"`

`PKT,"2019-09-25 09:00:00","2019-09-26 09:00:00",0.0`

`PKT,"2019-09-26 09:00:00","2019-09-27 09:00:00",0.0`

`PKT,"2019-09-27 09:00:00","2019-09-28 09:00:00",0.0`

`PKT,"2019-09-28 09:00:00","2019-09-29 09:00:00",0.0`

`PKT,"2019-09-29 09:00:00","2019-09-30 09:00:00",0.0`

`PKT,"2019-09-30 09:00:00","2019-10-01 09:00:00",7.3`

`PKT,"2019-10-01 09:00:00","2019-10-02 09:00:00",18.3`

`PKT,"2019-10-02 09:00:00","2019-10-03 09:00:00",2.4`

`PKT,"2019-10-03 09:00:00","2019-10-04 09:00:00",0.0`

Adding up those days will give us a total of 28.0 mm's of rain. This is the rainfall figure that will be saved to the soil reading for 2019-10-04.

### How it works overall

* Rainfall data will need to be loaded for soil readings every day after the probe reading have been uploaded to the database and before the processes to generate all the derived data.
* A process to do this can be triggered through the website or run automatically at a certain time. The process will update all soil readings that have no value for rainfall.
* Rainfall for a particular soil reading can also be updated manually as well. However it is suggested that a value be deleted and the process run again to make sure we are always getting the data from hortplus.
