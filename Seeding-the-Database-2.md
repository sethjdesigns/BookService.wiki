## Describe how you display SQL queries in the debug console?
You add "this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);" to the Bookservice method. This will print the db query to the output window.

## What method controls if related entities are loaded?
.Include

## What columns are used to create relationships between tables?
ForeignID columns

## How does entity framework map key relationships? What are the model object properties? 
It uses foreign keys to access other tables. You add the foreign key property to the object that needs to call on the external table. 

## What problems are caused by circular references?
You create a self-referencing loop. If the author table is referencing the books table, the books table will try and return the AuthorID. This creates a loop where the author table is trying to access data that is referenced in itself. 
