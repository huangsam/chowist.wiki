# Intro

This is meant to show the interactions between clients and our application. This is a work in progress and probably progresses as fast as the [Data Model](Data-Model) section.

## Current

Here's what I've got now

    x = Needs authentication
    [ ] GET /places
    [ ] GET /places/:time
    [x] POST /places

## Future

Here's what I'm thinking for the future

    x = Needs authentication
    [ ] GET /places
    [ ] GET /places?time={integer}
    [ ] GET /places?minparty={integer}
    [ ] GET /places?maxparty={integer}
    [ ] GET /place/:id
    [x] POST /places
    [x] PUT /place/:id
    [x] DELETE /place/:id