# Welcome to the InventoryCode wiki!

This is prototype Node inventory code that is used to collect and store available hardware information into the Orbit inventory database. The inventory database is accessed via a REST api that was written by one of our team members. It succeeds the original mysql based inventory database. Since the underlying DB has changed more than once I put the Database handling code into a separate library (for easier adaptation of database updates).

 