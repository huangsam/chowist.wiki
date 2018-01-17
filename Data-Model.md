This is meant to show the objects that we store in our database. Our current database of choice is MongoDB so it makes ER models a bit harder to do, so here's a rough sketch of what the current state and future state of the database will be.

Here's what I got now:

Place Model

- Address: `VARCHAR(256)`
- Latitude: `LONG`
- Longitude: `LONG`
- MinParty: `INT`
- MaxParty: `INT`
- Minutes: `INT`
- YelpLink: `VARCHAR(256)`
- Metadata: `JSON`

Rating Model

- Snippet: `TEXT`
- Stars: `INT`
- Place: `FOREIGN_KEY`