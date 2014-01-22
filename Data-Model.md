# Intro

This is meant to show the objects that we store in our database. Our current database of choice is MongoDB so it makes ER models a bit harder to do, so here's a rough sketch of what the current state and future state of the database will be.

## Current

Here's what I got now:

    place
        :address String
        :lat Float
        :long Float
        :minparty Integer
        :maxparty Integer
        :minutes Integer
        :yelp String

## Future

Here's what I'm thinking of for the future

    place
        :address String
        :lat Float
        :long Float
        :maxparty Integer
        :minparty Integer
        :minutes Integer
        :yelp String

Here are some things I have not implemented yet

    user
        :email String
        :name String
        :phone String
        :events Array
        :permissions Integer
    chat
        :name String
        :users Array
    event
        :capacity Integer
        :end Time
        :size Integer
        :start Time
        :users Array
        chat
        place