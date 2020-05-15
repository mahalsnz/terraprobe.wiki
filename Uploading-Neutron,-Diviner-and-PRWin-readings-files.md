## VSW versus Count
Terraprobe stores either uncalibrated VSW (Volumetric Soil Water) or uncalibrated Count values for a reading in the database. This is important as different Probe types report either uncalibrated VSW or uncalibrated Count values and we cannot generate a Count from a VSW.

However we can generate a calibrated VSW from a Count value with the folowing formula. The forumlas to get the calibrated values are:

**Calibrated VSW** = Uncalibrated Count * Slope / Intercept _Note: Slope and Intercept are from the calibrations of a Nuetron Probe_

**Calibrated VSW** = Uncalibrated VSW * Slope / Intercept _Note: Slope and Intercept are from the calibrations of a Diviner Probe_

### Calibrated VSW value

Where possible the user of Terraprobe wll only see the calibrated VSW value. The only places to see uncalibrated counts or vsw's is in the Readings Admin screen.

### Values uploaded by the differnet files
For the different file uploads the following reading values are uploaded:
* Neutron stores uncalibrated Count values and need a Probe with calbrations defined.
* Diviner stores uncalibrated VSW values and need a Probe with calbrations defined.
* PRWIN stores calibrated VSW values and are automatically uploaded against the Manual Probe which has Slope set to 1 and Intercept set to 0. (so it is also an uncalibrated value as well really).

## Neutron Probe
1. [Connect probe, laptop, which software etc]
1. You should now have a CSV file on your laptop with the same structure as [https://github.com/mahalsnz/soilmoisture/blob/master/soil/skeleton/tests/files/neutron_probe_test_upload_3_sites.csv](this)
1. Navigate to the File Upload screen via the main menu
1. Description is optional. Can be used to tag a set of uploads you do (eg. Load Last Season Data)
1. Select the Neutron Probe radio button
1. Click the Choose Files button. You may choose multiple files but for Neutron Probe it is best to do one at a time.
1. Click the Upload button and you will either get success message or error messages. Check below on how to fix error messages.

## Diviner Probe
1. [Connect diviner probe, laptop, which software etc]
1. You should now have a CSV file on your laptop with the same structure as [https://github.com/mahalsnz/soilmoisture/blob/master/soil/skeleton/tests/files/diviner_probe_test_21May2019_Pro96.csv](this)
1. Navigate to the File Upload screen via the main menu
1. Description is optional. Can be used to tag a set of uploads you do (eg. Load Last Season Data)
1. Select the Diviner radio button
1. Click the Choose Files button. You may choose multiple files.
1. Click the Upload button and you will either get success messages or error messages. Check below on how to fix error messages.

## PRWIN Readings
To get PRWIN readings data into the new Soil Moisture application you will need to use the PRWIN Print and Export facility.

As opposed to Nuetron and Diviner uploads, PRWINuploads include the Full Point and Refill readings for a site as well as any irrigation type fields like Meter,Effective Rain, DWU etc.

1. In PRWIN -> File -> Print and Export -> Readings
1. Select which Season, Technician and Sites you want to export.
1. Select the File Options tab and make the selections you need. Here is a some screenshots to help.[[https://docs.google.com/document/d/14OzObmZXB6MLKTYjsQzEyDADfV5sL8c2jlb6sle16q0]]
1. You should now have multiple TXT file on your laptop with the same structure as [https://github.com/mahalsnz/soilmoisture/blob/master/soil/skeleton/tests/files/S0000071.TXT](this)
1. Navigate to the File Upload screen via the main menu
1. Description is optional. Can be used to tag a set of uploads you do (eg. Load Last Season Data)
1. Select the PRWIN reading radio button
1. Click the Choose Files button. You may choose multiple files.
1. Click the Upload button and you will either get success messages or error messages. Check below on how to fix error messages.

## Error Messages