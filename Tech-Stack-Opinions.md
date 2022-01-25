## TypeScript

#### WHY?

Even in languages like Python, when writing a larger application you'll often want to specify types of some sort. When we have a "User" object composed of 6 different, nested properties, using TS instead of just JS provides a meaningful way to make sure the data we are passing around has the correct contents at least at transpile type. Editors also can outline errors and provide autocomplete based off of better typing. Overall, it creates a safer, more correct application for very little additional dev time.

## Express

#### WHY?

We teach express as part of bootcamp. We don't want to be changing that up for now.

## React

#### WHY?

Same reason as Express. It's popular and what we expect everyone to know after bootcamp.

## SQL

For a VMS, we have 3 main tables: a "event" table, a "shift" table, and a "user" table. A user signs up for an event, creating an entry in the shift table. Getting this information in SQL for all events a user is signed up for isn't too difficult:
```sql
select * from shift join event on event.id = shift.event where user = "<some user id>"
```

With Mongo (or NoSQL), we may have to go through every event with a filter the same way, where events and shifts are probably a combined table. This functionality isn't bad, other than that it can get inconvenient to retrieve and validate certain information. The main problem, though, comes when you need to update multiple collections as the same operation.

Let's imagine an admin has "checked" off everyone's shift after it's done and the hours need to be dispersed to each "user" that was signed up for that shift. To do this, ignoring other issues, we need to update the user collection hours and check off that user on the particular event. This is 2 separate tables needing to be updated. Because Mongo, and usually NoSQL, doesn't support transactions with ACID compliance, you cannot update both tables at the same time and fail if one of them fails. If you check off a user for an event in the "event" collection but the hours fail to update in the "user" collection for whatever reason, you're going to be left in a state with one collection that's correct and one that isn't. Fixing this isn't easy; we have to somehow find which event was marked that caused the user not to update. We could log this and update it manually but that's annoying.

## Unit testing -- React Testing Library (RTL)

#### Why?

We also looked at Enzyme for unit testing but Enzyme and its adapters seem to have discontinued development due to lack of maintainers. RTL is maintained and used by Facebook/React and so support is continued and mostly guaranteed in some way.