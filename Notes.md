[Back to start](https://github.com/kn222gp/1dv608-Project/wiki)  

## Notes  

### Notes for supplementing  

Daniels feedback:  
  
_Notes from examination:_  
 _Input is lost when failing to add all fields._ - ****Done!****  
 _I would like to list or browse songs._  - ****Done!****  
  
 _All in one model. Divide into Artist, Song, DAL etc..._ - ****Done!****  
 _String deps_ - ****Done!****  
 _Error strings from model_ - ****Done!****  

---

* Changed the way throws of exeptions from model layer works and put error handling of inputs directly in the view. For example if the posted field is empty.
* Added a button. This button, once clicked, lists all songs in the database.
* Removed string dependencies by putting the string in a static variable.
* Changed some names to better represent what they do.
* Added Use-cases, which I had forgot to do before. Now there is use-cases, test-cases and requirements.
* Found a bug where I could only add songs to existing artists. This is now fixed and I can add artists and songs from scratch.
* Added a regex. This regex check so that the input fields only contains numbers or captial/lowercase alphabetic characters. Dollarsigns, slashes etc are not allowed.
* Added a login functionality for admin.
* Added delete functionality for admin.
* Refactored code so that I now have DAL classes. Example ArtistDAL and SongDAL.
* Added class diagram to github.