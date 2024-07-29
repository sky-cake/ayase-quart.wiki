# Context
- Search engine indexes are analogous to database tables
- An engine can have multiple indexes
- Each index stores documents (~= db rows)
- Sending data in bulk from the db to the search engine is refered to as ingesting
	- Can take some times (inverted indexes, stemming, pages, blocks, etc...)
- Each engine integration should support adding documents in an idempotent way via unique key checks
	- Running the same commands shouldn't create duplicate search results

# General concerns
AQ operators are mostly concerned with these 3 things:  

## Creating indexes or deleting them
- Done through the admin UI

## Ingesting data
- Seed data
	- Within the `src` dir
	- `python -m search load ck a`
- New incoming data
	- Done through async tasks, crons or events
- Deletes due to takedown requests
	- Attached to admin gui events

## Snapshoting and restoring indexes
- To save on ingestion time in case of failure
- This is tricky, and search index specific
- Should probably be accessible through the UI