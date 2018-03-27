## Central Authentication Service (CAS)
CAS is how most SGA web applications authenticate users. This is the Marist login page that iLearn, myMarist, and other Marist web applications use as well. There are various libraries out there for a multitude of platforms that allow integration of CAS authentication into web frameworks.
For Ruby on Rails applications, we use our own fork of rack-cas. This al- lows us to append a sub-URI onto service requests (e.g., appending /rollcall). For PHP, we generally either use phpCAS or laravel-cas.

## LDAP Server
The LDAP server is used for looking up user information. See CommonKey for the credentials.

## CommonKey
CommonKey is what we use for storing all our passwords. Don't store personal passwords here. The CIO, DCIO, Lead Developer, and DevOps Lead should have access to this. 

## Google Drive
The Google Drive is where we store all of our presentations, agendas, minutes, and documents that correspond to the IT Council. 