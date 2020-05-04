## Specifying Sites Root Zone
You can specify up to 3 root zones for each site and each site must have at least 1 root zone (RZ1). The top of the root zone will always be zero so you need to select the bottom of the root zone from the list.

[[images/site_rootzones.png]]

## Specifying Sites Depths
You can specify up to 10 depths for each site and each site must have at least 1 depth specified. Each depth is linked to a horizontal equation (he) which should be in sequential order. Depths are between 0 and 120 centimeters and can be selected from the a list for each depth he.

[[images/site_depths.png]]

## Calculating a Root Zone

The rules for calculating a Root Zone are:

* Each Depth VSW reading in 10cm increments are calculated as is if it matches a Site Depth horizontal equation (he) to get a _known value_. eg Probe VSW reading for depth 40 of 34.4 for Site that has a depth_he3 of 40 **adds** 34.4 **to total root zone**

* If there is a gap between 10cm increments and we know the two readings either side of that gap, we total those two readings and then divide by 2 to get a _linear interpolated value_. eg Probe VSW reading for depth 60 of 31.2 and Probe VSW reading for depth 80 of 25.3 for a site that does not have have a depth_he for 70 **adds** 28.25 **to total root zone**

* If there is a gap between 10cm increments and we know only one reading either side of that gap, we use that known reading to get a _interpolated value_. eg Probe VSW reading for depth 20 of 43.6 and no known reading for depth 0 for a site that does not have have a depth_he for 10 **adds** 43.6 **to total root zone**

Once these rules are applied to each depth between a root zone in increments you will have 

Please refer to these spreadsheets for working examples.
* [Envy Site Spreadsheet](https://docs.google.com/spreadsheets/d/1iT6-2xlBCdmmpUORK9QvtKXnVr4VGEbjYR4MTXZjWwk)
* [Test Site Spreadsheet](https://docs.google.com/spreadsheets/d/1tz9kwkICMXdLSLKCksOVytjTV0hg3SUFZ7Ng4uPwVWA)