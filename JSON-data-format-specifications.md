With the JSON data format we're working on, we want to provide the most simple solution possible and leave out much of the TEI XML metadata.  

# Example

Here's a summarized example of a converted JSON file of Vergil's Aeneid (at https://github.com/cltk/latin_text_perseus/blob/master/json/vergil__aeneid.json):
```json
{
   "meta": "book-line", 
   "author": "vergil", 
   "work": "aeneid", 
   "text": {
              "1": {
                       "1": "Arma virumque cano, Troiae qui primus ab oris", 
                       "2": "Italiam, fato profugus, Laviniaque venit",
                        ....
              },

              "2": {
                        .... 
              }

              ...
    }
}

```

# Definitions

The fields are defined as follows: 

* **meta**: String - either "book-line" or "book-chapter-section" as dictated by the structure of the XML document. Adding an alternative form may be necessary here.  This will be used for parsing how deep the content is nested in the **text** parameter.
* **author**: String - the slug of the author, lowercase, ideally as spelled in the author's directory name on this corpus
* **work**: String - the slug of the work title, which will be used by the reading interface to reference the work
* **text**: Dict - the actual text of the document, nested as described in the **meta** parameter.   

# Meta values taxonomy

These are the acceptable meta values that our frontend will be built to save and render to the page: chapter, chapter-section book-chapter, book-chapter-section, book-line, and poem-line, fragment, fragment-line, line (as in plays).



# More?

Because it's challenging parsing all the documents in various formats, we've been trying to keep this as simple as possible. It may become necessary to include more data in the future. Addressing concerns here sooner rather than later will save a lot of headaches for everyone involved, so if you think of something that would be useful here, please open an issue. 







