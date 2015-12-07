## Getting Started
1. Copy the calendar37 folder to your craft/plugins folder.
2. In Craft CP/plugins, click to install.
3. Put into a twig template:  
`{% includeCssResource "calendar37/calendar.css" %}`   //for some default styling  
`{{ craft.calendar37.calendar_full()|raw }}`        //for a basic calendar  
