## What class handles seeding the database?
The Configuration class.

## What method do you call on to seed the database?
The seed method.

## How do you make sure you don't add the data twice?
3 ways. Use AddOrUpdate, or Upsert, or delete your initial data after migration.
