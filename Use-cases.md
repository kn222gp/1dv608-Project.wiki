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

####Use-case 5
#####Preconditions
* User have navigated to page. Use-case 1

#####Scenario
* User clicks the link to add song.
* Site sends the user to a new page.
* Site renders a form with three input fields and an add button.
* A link to go back to start page is shown.

####Use-case 6
#####Preconditions 
* User have navigated to add page. Use-case 5

#####Scenario
* User write text in artist field.
* User write text in song field.
* User write text in chords field.
* User press Enter.
* Site gives the user feedback in text, saying the song has been added.

#####Alternative scenario 1
* User write text in artist field.
* User press Enter.
* Site gives the user feedback in text, saying song field cannot be empty.

#####Alternative scenario 2
* User write text in artist field.
* User write text in song field.
* User press Enter.
* Site gives the user feedback in text, saying the chords field cannot be empty.

#####Alternative scenario 3
* User write text in artist field.
* User write text in song field.
* User write text in chords field.
* User press Enter.
* Site gives the user feedback in text, saying the song already exists.

#####Alternative scenario 4
* User write text in artist field.
* User write text in song field including html tags.
* User write text in chords field.
* User press Enter.
* Site gives the user feedback in text, saying the song field contains forbidden characters.