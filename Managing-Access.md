# SGA Website

Managing access for the [[SGA Website]] is fairly simple. You'll need to get into the database. Depending on which environment you are doing this in the url will differ.

Learn how to get into the [[Database]] if you haven't already.

## News Article and Red Rant Roles
1. Add the `cwid` of the person who will be taking on this role into the `People` table
2. In the `PersonRole` table insert a row with the students `cwid` and the roleId corresponding to the role you want to give them (See `Roles` table) 
3. To verify this worked have the student go to `/admin/news` or `/admin/rants`

## Parking Appeals Role
1. Add the students cwid into the `AdminTable`
2. To verify go to `/parking-appeals` and there should be an admin button towards the bottom

