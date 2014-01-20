# Data Model

## Current

Here's what I got now:

    place
        :address String
        :lat Float
        :long Float
        :party String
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