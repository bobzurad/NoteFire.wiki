## features/changes needed before release
* privacy policy 
 * also explains that notes are encrypted and can't be read on the server
* add dateUpdated property to notes
* minify css & js

## tech debt
* getNotes() should query only the first 300 characters of each note from Firebase, not the entire body of each note

## future plans (in no particular order)
* tinymce textarea height expands with browser window
* search notes
* tag notes
* attach images (must research this first. allowed by Firebase Storage?)
* share a note: public link to note
 * does not require authentication to view shared/public note
* gravatar integration
* default sort by last modified date
* OAuth providers
 * Facebook
 * Twitter
 * Google
 * GitHub
* verify account email
* "loading notes" spinner on home page