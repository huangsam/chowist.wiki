This is meant to show the objects that we store in our database. Our current database of choice is MongoDB so it makes ER models a bit harder to do, so here's a rough sketch of what the current state and future state of the database will be.

Here's what I got now

    place
        :address String
        :categories Array (String)
        :lat Float
        :long Float
        :minparty Integer
        :maxparty Integer
        :minutes Integer
        :rating Float
        :snippet_text String
        :yelp String
