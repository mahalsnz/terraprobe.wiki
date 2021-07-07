## Create Soil Profile Type

Create in Admin Area

Each Soil Profile Type should have a name and color

[[images/soil_profile_type.png]]

## Assign Soil Profiles to Site Depths

Every depth for a site can have a Soil Profile Type.

Assign each active depth to a Soil Profile.

[[images/soil_profile_to_depths.png]]

## Rooting Barrier

Every Site can have a Rooting Barrier. This should correspond to a depth that has been assigned to a Soil Profile Type.

[[images/site_rooting_barrier.png]]

## Getting Soil Profiles through the Site API

Each profile corresponds to a depth (horizontal equation). You need to match that to the profile. eg profile1 corresponds to depth1


    "profile1": {
        "name": "Loam",
        "color": "#e1e41b"
    },
    "profile2": {
        "name": "Loam",
        "color": "#e1e41b"
    },
    "profile3": {
        "name": "Silt",
        "color": "#6e5959"
    },
    "profile4": {
        "name": "Organic",
        "color": "#0a9e14"
    },
    "profile5": {
        "name": "Loam",
        "color": "#e1e41b"
    },
    "profile6": {
        "name": "Clay",
        "color": "#868383"
    },
    "profile7": {
        "name": "Clay",
        "color": "#868383"
    },
    "profile8": {
        "name": "Organic",
        "color": "#0a9e14"
    },
    "profile9": null,
    "profile10": null,

`

For the Graph displaying the Soil Profile of a site, it creates an object like the below to create the image.

`
[
    {
        "name": "Silt",
        "color": "#787373",
        "depth": 20
    },
    {
        "name": "Loam",
        "color": "#c3b822",
        "depth": 30
    },
    {
        "name": "Silt",
        "color": "#787373",
        "depth": 40
    },
    {
        "name": "Silt",
        "color": "#787373",
        "depth": 50
    },
    {
        "name": "Silt",
        "color": "#787373",
        "depth": 60
    },
    {
        "name": "Loam",
        "color": "#c3b822",
        "depth": 80
    },
    {
        "name": "Loam",
        "color": "#c3b822",
        "depth": 100
    },
    {
        "name": "Loam",
        "color": "#c3b822",
        "depth": 120
    }
]
`
