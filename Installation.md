1) Clone the byu-calendar-reader folder.

2) In the current version you will need to edit the following lines in the byu-calendar-reader.php file for your college/department:
* 58-66 (change images and department id's)
* 73 (make sure this lists your department id's)
* 93-101 (this needs to have your id's and the category/department names)
*107 (this is the categories you want to show primarily. Please view the note for line 270)
*116-117 (These need to be changed to whatever you do not want to automatically appear on the widget or calendar page)
*270 (if you are not using just the college or department id** as the category id in first_query you will need to list out your categories individually(see example below).)

Example for 270: 
$url1 = $options["byu_url"] . 'categories=288+275+276+277+278+279+280+281' . '&event[min][date]=' . date('Y-m-d') . '&event[max][date]=' . date("Y-m-d", mktime(0, 0, 0, date("m")+$options["getMonths"],   date("d"),   date("Y")+$options["getYears"]));

** The college ID is the parent category for your college that encompasses all departments under it. For instance, the College of Physical and Mathematical sciences has the parent category 274 which has children categories "The College" = 288, "Chemistry & Biochemistry" = 275, etc. When using this plugin you may use the variables predefined so that changes are easy, however, for this particular option it may have problems with multiple categories in the first query variable. If your department or college needs more than one I would suggest editing the source code itself as debugging and fixing the predefined variable may not be time efficient.

***Note: This plugin was made on the beta system, for this reason lines 108 and 231 of the byu-calendar-reader file as well as lines 451 and 489 on the admin-menu.php