## 06/10/19
* Team meeting with Aiden
* Git and Trello setup
* Planning
* Redesigned and changed the GUI to fit the new brief
* Applied new GUI layout and styling to the application
* Started rearranging and changing code from the old application to fit the new GUI

***

## 7/10/19
* Did research on childrens' applications and learning tools, and made design decisions regarding implementation and design in consultation with Aiden w.r.t. the results.
* Added a toggle button for background music
* Added "?" help buttons throughout the GUI - to act as a guide for a child user
* Rearranged/pieced together code from old controller classes to the new controller classes to fit the new GUI
* Began re-implementing functionality from the old application based on the new code and GUI
* Deleted unnecessary files and classes

***

## 8/10/19
* Reimplemented audio functionality - changed so it is now created in the background instead of through the GUI
* Deleted unused pieces of code to tidy up after rearranging and changing old code
* Debugging my changes

***

## 9/10/19
* Added functionality to "?" help buttons to show help messages for each feature
* Made the messages for "?" buttons show up on hover
* Experimented with colour scheme to fit the help buttons with the rest of the GUI

***

## 10/10/19
* Wrote and added the help messages to all "?" help buttons
* Applied CSS to video player and changed the look and feel of that scene to fit the overall design
* Adding text selection functionality for video creation process - able to select chunks of text and add them to a list, delete them from this list, or rearrange them in the list by moving them up or down - made it so that the video is made using all text within the list.
* Added safety feature - videos can now only be made from one search term
* Tidied up code and deleted unused code and imports
* Tidied up GUI - specifically video player
* Added a label that dynamically displays the number of videos available in the table on the home screen

***

## 11/10/19
* Updated .gitignore
* Added comments to a large amount of code
* Fixed minor error handling issues
* Allowed voices to be displayed in a more user-friendly/readable string format on the GUI, but make sure the voices are still able to be selected and used
* Edited styling of help buttons

***

## 12/10/19
* Changed GUI layout and added more help buttons
* Added multiple music options for the background music
* Added a dropdown box with string representations of each song in it, so the user can select a background song and play it, and added the functionality to this, making it work with the toggle button as well.
* Added more prevention of mistakes and error handling such as disabling the play and delete buttons if there are no videos available, and removing unnecessary dialogs/popups.

***

## 13/10/19 - N/A

***

## 14/10/19
* Fixed the background music by manually uploading the music files to github

***

## 15/10/19 - N/A

***

## 16/10/19
* Experimented with colour scheme
* Applied final colour scheme to the GUI background, buttons, text, etc.
* Fixed broken serialization
* Changed layouts of all scenes to tidy them, declutter them, and make sure everything is aligned and flows naturally
* Added and implemented a dynamic notification icon on the review button to show numerically how many videos the user needs to review

***

## 17/10/19
* Updated .gitignore

***

## 18/10/19
* Commented a large amount of code and added JavaDocs to several classes
* Set up and made the skeleton for my report and the user manual

***

## 19/10/19
* Commented a large amount of code and added JavaDocs to several classes
* Deleted unnecessary code and files
* Refactored NewHomePage and NewVideoCreation to the names HomePage and VideoCreation for readability and so that the names reflect the purpose of these classes. Changed all references to these throughout the rest of the code to fit the new names.
* Remove println statements from debugging etc. to tidy up the code, and to make sure nothing is being printed to the console when the application is in use.
* Rearranged and re-commented controller classes, as well as the CSS stylesheet, to make them easier to read and traverse/change
* Made play/delete buttons unusable until a video has been selected
* Added another safety feature: Protect children from seeing inappropriate content by disallowing the search of "naughty"/inappropriate words.
* Disallowed spaces in video names, and disallowed the use of "naughty" words in video names
* Added gradients to the styling of the GUI - specifically the background
* Changed the layout of the GUI so it appeared more spacious/less cluttered

***

## 20/10/19
* More comments and javadocs added
* Shorten help messages that show up when you hover over "?" help buttons - make it more usable for children
* Brighten the background colours - were too faint before
* Removed unused CSS code
* Added extra "?" help buttons for new features

***

## 21/10/19
* Added a star icon and "?" help button to the review player - basis for favourites system
* Updated serialization to include a Boolean favourite aspect 
* Added extra column in the table on the home page representing whether each video is a favourite or not
* Added all code to implement the favourites system - child can now click the star in the review video player to add it to their favourites - this is represented in the table on the home page as well.
* Updated styling of table on the home page to accomodate the new column
* Naughty word checking wasn't completely working as expected, so fixed this
* Worked on the user manual
* Worked on the report

***

## 22/10/19
* Researched and designed a title/logo/header image for the application
* Revised the design of the home page - added the large title image and changed the size of the screen
* Added new sections to the readme file
* Made sure the notification icon on the review button didn't change colour
* Added extra bad words to the inappropriate word blocker for the wiki search functionality - was missing some basic ones

***

## 23/10/19
* TableView of videos on the home page now shows a star icon in the "favourite" column if the video has been added as a favourite, rather than "true" or "false"
* Fixed the TableView column widths based on the above change
* Added code that reduces the delay time between the user hovering over a help button and the help text actually appearing
* Worked on the user manual
* Worked on the report

***

## 24/10/19
* Removed commented-out code and unnecessary spaces
* Added comments to methods and classes that were missing them
* Changed the comments and tooltips to fit the new icon of the favourite button - from "star" to "heart"
* Took screenshots and edited these for the user manual
* Met with Aiden and finished the user manual together

***

## 25/10/19
* Added references to libraries, jar files, this repository, and fonts to the readme file
* Refactored the VideoCreationController and RatingController classes so that their helper methods are in new helper classes named VideoCreationControllerHelper and RatingControllerHelper respectively.
* Made extra changes to ReviewControllerHelper and ReviewController to further refactor these classes.
* Shortened classes by removing unnecessary methods
* Added to the HomePage javadoc to make it clear that this is the main class of the application (a.k.a. the class you run the application from)
* Edited the tooltip texts
* Worked on my report

***