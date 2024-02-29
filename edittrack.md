# What is it?

edittrack is a javascript library developed at camptocamp to manage a track; a single line connected to control points.
https://geoblocks.github.io/edittrack/schm.html?trackId=1250755006

As we will see later, the library is currently used exclusively for outdoor activities: hikings, velo, mountainbike, ...
But there's nothing preventing for other usage were you have to follow routes with defined via points.

# History of the project

Started around 2018 for the swiss rando association.
They needed a tool to let the users plan there next hiking.
We developed inside there project what will later become edittrack.

A couple of years later, Guillaume extracted the code from the project into a standalone library because
he needed the functionalities for a personal project.

Until 2022, the project was inactive but we started to use it again for one of our biggest GIS project in switzerland: schweizmobil
We were in the process of rewriting there's website and they also needed a tool to let the users draw tracks.
The already had a similar functionality but the code was very hard to maintain.

We modernized the code by switching to typescript and added to POI feature.

Finally, last year, we started to work again for the swiss rando association and part of the contract was to 
provide once again a tool to let the users draw tracks.


# Architecture

## Control points and segments

The core of the code handles control points and segments between them.

## Interactions: draw, modify, remove
Via the interactions, the user can draw, move and delete control points.

 - Create new control points with click: adds a new points at the end of the track
 - Draw a segment: create a new point on the segment at this location
 - Click on a point: remove the point and re-compute the segment between the adjacent points

## Routers
To compute the route between to points (we call it snapping to the network), we have developed two routers. One using OSRM and the other one using GraphHopper.

There jobs is to connect to an existing OSRM or GraphHopper server and to compute the best path between the points, and give the line back to edittrack.

Because it was needed by schweizmobil, the snapping is optional and is only triggered if both points are close enough to a road.

## Profiler
For both schweizmobil and sww projects, the customers wanted to have an elevation profile displayed in the interface.
So we need to get the elevation values for all the points of the lines. We have introduced a profiler that computes this from the line:
 - directly from the router result if the backend supports 3d coordinates
 - by fetching the data from a swisstopo webservice

## History Manager
Finally, edittracks come with a simple history manager that let the user undo and redo their actions.


# Future

We are currently working on the multiple line support for swiss rando. There need if to be able to plan tracks that spans to multiple locations: you start at one location, the take a bus, hop off and continue walking

