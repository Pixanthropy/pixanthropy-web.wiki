#Overview
Hashtags (text prefixed with # and terminated with a non-alpha character) are used to describe, group, and discover related mementos. Hashtags can be entered in the Memento's description text. Multiple hashtags can be associated with a single memento. When entering a hashtag, available matching tags should be suggested to the user. Hashtags should also be highlighted in the editor control, if possible.

##Requirements
- [ ] Hashtags are searchable from the user's memento feed
- [ ] Matching hashtags are suggested when typing a hashtag in the Memento description editor 
- [ ] Hashtags are hyperlinked to the `/hashtag/{hashtag_without_pound_sign}`
- [ ] Search is case-insensitive
- [ ] Minimum length of hashtag? (not including `#`)
- [ ] Don't search API for hashtag values until minimum length is reached (not including `#`)

#Technical Specifications
##Database
###Hashtags Table
Create a table for hashtags. Hashtags are stored in lower case. Hashtag value is a unique index (key?). There's really no other information which seems necessary for that table.

###Memento Hashtags Table
Cross-reference table to store relationship between `Hashtags` table and `Mementos` table. Fields include:

* MementoId
* HashTag

##API
###Create & Update Memento
When memento's are created or updated, parse the description field for any instances of hashtags and update the `Hashtags` and `MemementoHashtags` tables accordingly.

**Routes:**  
  `POST: /api/mementos`  
  `PUT: /api/mementos/{id}`  
  
**Rules for Hashtag Parsing:**  
* Must contain at least one alpha character
* Hashtags cannot contain spaces or non-alphanumeric characters with the exception of underscore (allowed characters include upper- and lowercase letters, digits, and underscore)
* Max length: 50
* No min length
  
  
###Memento Details
**Route:** `GET: /api/mementos/{id}`  
**Response Body:**  
Memento Description property should be edited to replace instances of hashtags in the text with HTML hyperlinks as follows: `<a href="~/hashtag/{hashtag_value}">#{hashtag_value}</a>`.  
  
  
###Search Hashtags
The hashtag search route will return paged memento data (`MementoBadgesResponse`) with mementos containing the hashtag value. Use the _last query timestamp_ to return new mementos with the next page.  

**Route:** `GET: /api/hashtag/{value}`  

**Querystring Parameters:**  
* skip count
* Page size
* last query timestamp

**Response Body:**  
Return memento data as an enumerable of `MementoBadgesResponse` sorted by the Memento's date created in descending order.