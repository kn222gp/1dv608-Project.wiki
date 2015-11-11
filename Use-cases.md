##Use-cases

####Use-case 1
* User navigate to the site.
* Site renders the start page.
* A welcome text is shown together with a search field, a list songs button and a link to add songs.  

---  

####Use-case 2
#####Preconditions
* User have navigated to page. Use-case 1  

#####Scenario
* User click on the list songs button.
* Site renders the list of songs in the database inside a fieldset. This is rendered below the link to add songs. The page remains the same otherwise.  

---  

####Use-case 3
#####Preconditions
* User have brought up a list of songs. Use-case 2 or Use-case 4

#####Scenario
* User click on one of the shown songs.
* Site sends user to new page.
* Site renders selected songs title and chords for that song.
* A link to go back to start page is shown.

---  

####Use-case 4
#####Preconditions
* User have navigated to page. Use-case 1  

#####Scenario
* User write text in search field and press Enter.
* Site renders a list of songs in the database inside a fieldset that matches the searched value. This is rendered below the link to add songs. The page remains the same otherwise.  

#####Alternative scenario 1
* User write text in search field and press Enter.
* Site renders error message saying, 'Not found in database.'.  

#####Alternative scenario 2
* User does not write text in search field and press Enter.
* Site renders error message saying, 'You have to write something in the search field.'.

---  
