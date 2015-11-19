##Use-cases

####Use-case 1
* User navigate to the site.
* Site renders the start page.
* A welcome text is shown together with a search field, a list songs button, a link to login and a link to add songs.  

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

---  

####Use-case 7
#####Preconditions
* User have navigated to page. Use-case 1

#####Scenario
* User clicks the link to login.
* Site sends the user to a login page.
* Site renders a form with two input fields and a login button.
* A link to go back to start page is shown.

---  

####Use-case 8
#####Preconditions
* User have navigated to login page. Use-case 7

#####Scenario
* User enter Admin in the first input field.
* User enter the Password in the second input field.
* User click the login button.
* User are sent to the start page.
* Text are presented that user is logged in as admin.
* A logout button is shown.  

#####Alternative scenario 1
* User enter wrong username (ex. Guest) in the first input field.
* User click the login button.
* Site renders error message saying that password is missing.
* The text in the first input field is saved. (in this ex.: Guest).  

#####Alternative scenario 2
* User enter wrong username (ex. Guest) in the first input field.
* User enter wrong password (ex. pass) in the second input field.
* User click the login button.
* Site renders error message saying that username of password is wrong.
* The text in the first input field is saved. (in this ex.: Guest).  

#####Alternative scenario 3
* User click the login button.
* Site renders error message saying that username is missing.  

---  

####Use-case 9 
#####Preconditions
* User have logged in. Use-case 8
* User have brought up a list of songs. Use-case 2 or Use-case 4

#####Scenario
* Site now show delete buttons next to each song instead of only showing the songs.
* User click on delete button next to a song (ex. testsong) in the list.
* Site sends the user back to start page.
* User do use-case 2 or use-case 4.
* The song (in this ex.: testsong) is now removed.  

---  

####Use-case 10 
#####Preconditions
* User have logged in. Use-case 8

#####Scenario
* User click the logout button.
* User is sent to start page.
* The logout button is removed and a link to login page is once again shown.
