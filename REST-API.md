This is meant to show the interactions between clients and our application. This is a work in progress and probably progresses as fast as the [Data Model](Data-Model) section.

Here's what I've got now

    GET /api/places - Selects all places
    GET /api/places?time=:time - Selects places that take :time (integer) or under to eat
    GET /api/places?min=:min - Selects places with a party size of at least :min (integer)
    GET /api/places?max=:max - Selects places with a party size of at most :max (integer)
    GET /api/places?rating=:rating - Selects places with a score of at least :rating (float)
    GET /api/places?category=:category - Selects places that have a specific :category (string)