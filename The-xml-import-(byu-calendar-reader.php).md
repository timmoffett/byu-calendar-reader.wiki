Options array (lines 49-119)

- This array sets the basic options used in many places throughout the plugin.
- For use outside the CPMS site please change the img_defauts array (lines 57-67), widget_categories1, first_query, auto_not_showWidget, and auto_not_approve. (may be replace by a variable in later versions)
- widget_categories2 is set to the 7 main categories (will need to be changed to secondary categories for your college)

Import (lines 122-353)

- Here is where the tables are set in the database and the information is loaded.

** As you look at the imports you will notice that it will only load the first tag and first department Id, this is because the CMPS office does not use the parent category or tags, if someone wants to change this please feel free to send a pull request and update this.

Database Management (Lines 355-410)

- Each section is pretty self explanatory, the first two are the most important, clear and set database, the rest is just working with custom settings for individual events that are set by the app.