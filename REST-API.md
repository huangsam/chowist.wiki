# Intro

This is meant to show the interactions between clients and our application. This is a work in progress and probably progresses as fast as the [Data Model](Data-Model) section.

## Current

Here's what I've got now

    x = Needs authentication
    [ ] GET /places - Selects all places
    [ ] GET /places?time=:time - Selects places under :time minutes
    [ ] GET /places?min=:min - Selects places with a party size of at least :min
    [ ] GET /places?max=:max - Selects places with a party size of at most :max
    [x] POST /place - Creates a new place

## Future

Here's what I'm thinking for the future

    x = Needs authentication
    [ ] GET /places - Selects all places
    [ ] GET /places?time=:time - Selects places under :time minutes
    [ ] GET /places?min=:min - Selects places with a party size of at least :min
    [ ] GET /places?max=:max - Selects places with a party size of at most :max
    [ ] GET /place/:id - Select one place given an :id
    [x] POST /place - Creates a new place
    [x] PUT /place/:id - Update one place given an :id
    [x] DELETE /place/:id - Remove one place given an :id