# Google Maps API

## Introduction

This page gives some information about how to use Google Maps Javascript API to facilitate our website.

## Responsibilities of Frontend and Backend

### Frontend

- displaying a map
- provide an interface for searching a place with some name
- get the place ID of a location
- get the geometric information of a location (represented by a place ID)
- send the place ID and geometric information to the backend

### Backend

- storing the locations (name, place ID, longitude/latitude) in the database
- support searching saved locations by name and position

## Development Details

### Frontend

#### Overview

We will be using the "embedded map"; it is an interactive map that can inserted in the web page.

Official [example](https://developers.google.com/maps/documentation/javascript/examples/map-simple?authuser=0).

[Quick start](https://developers.google.com/maps/documentation/embed/start).

[Full documentation](https://developers.google.com/maps/documentation/javascript/reference/?authuser=0).

#### Interact with the Backend Using Place ID

While displaying a map in the web page is straightforward, the frontend needs to cooperate with the backend in order to support saving the location of a room and searching a room within some radius, and this is where [place ID](https://developers.google.com/places/place-id?authuser=0) should be used. A place ID uniquely represents a location, and **the frontend needs to send this ID to the backend when a place is to be stored in the database**.

In addition, the longitude and latitude of a location represented by some place ID can be retrieved using [getDetails](https://developers.google.com/maps/documentation/javascript/places?authuser=0#place_details_requests). **The frontend also needs to send this geometric information to the backend**.

### Backend

Not surprisingly, the backend needs to save the information related to rooms in the database, and the difficult thing is to search them. Luckily, the database we use, MongoDB, supports storing and searching geospatial information.

[Geospatial querying example](https://docs.mongodb.com/manual/tutorial/geospatial-tutorial/).

Thank MongoDB, thank Mr. Goose.
