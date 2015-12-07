## Getting Started

### Installing
1. Copy the calendar37 folder to your craft/plugins folder.
2. In Craft CP/plugins, click to install.


### Making it display a calendar
1. Put into a twig template:  
`{% includeCssResource "calendar37/calendar.css" %}`   //for some default styling  
`{{ craft.calendar37.calendar_full()|raw }}`        //for a basic calendar  
You should now have *something* appearing on your front end, but it might not even have dates yet. Keep going:
2. In Craft CP/plugins go to the settings for Calendar37, fill in as much as you can (use the examples).


### Adding event-occurrences
Coming soon!