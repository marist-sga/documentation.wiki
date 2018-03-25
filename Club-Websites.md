# OmniUpdate

OmniUpdate is the content management system for the club websites. It is a pretty horrible application, and it's difficult to navigate and manage. There have been rumors that it'll be replaced, but some palms need to be greased first, so who knows when it'll happen.

### Creating a club

To create a club, go to the “Admin Panel” section of the sidebar, go to the “Manage Clubs” page, and then click on “Create a Club”. You’ll need the club name, club ID, and the council they are a part of. The Club ID corresponds to the bank account code, and you can get this information from the Chief Financial Officer. You can get the council the club is a part of from the Vice President of Club Affairs.

### Modifying or deleting a club

Modifying or deleting a club requires direct access to the database. Log into phpMyAdmin, and go to the clubs table of the database and edit or delete the row corresponding to the club.

## Users

### Adding New Webmasters

_Note: You'll need to either be on the Marist network or logged in with the VPN client to access OmniUpdate._

1. Collect the CWID of the User you are adding.
2. Go to the [Users](https://cms.is.marist.edu/10/#oucampus/Clubs/Clubs/setup/users) page.
3. Click "New".

### Managing webmasters
Note: Please only allow one webmaster per club. Allowing multiple web- masters causes content conflict issues that are a pain to resolve.
Creating webmasters
1. Click on the “Setup” tab, then “Users.” 
2. Click on the “New User” button.
3. Fill out the form:

OmniUpdate User Information
1. Username: CWID@marist.edu
2. First name: Webmaster’s first name
3. Last name: Webmaster’s last name
4. Email: CWID@marist.edu
5. User Restrictions
6. User Level: “8-Designer”
7. Approver: “None”
8. Toolbar: “CSS Strict”
9. Uncheck “Create Group”
10. Click “Submit”.

Additionally you can allow them to edit the source code. Only do this if they requested it and know what they're doing. 

Modifying/deleting webmasters
Click on the “Setup” tab, then “Users”. You can edit or delete each row/user.
