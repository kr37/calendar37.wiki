## Overview  
When it comes to actually outputting the calendar, Calendar37 comes with default template, but you may override this with twig and make it display any way you want.

You can view the default template at `craft/plugins/calendar37/templates/_calendarOneDay.html`

## How to override the default template

Create your twig template as `craft/templates/_calendarOneDay.html`  If that file exists, it will be used.

    {# Output one day's worth of events #}

    {% if (nodate != 'yes') %}
    	<p class='date {{newMonthCss}} {{monthCss}} {{otherCss}}'>";
    	{%- if !calupdate %}<input type='checkbox' name='add{{date}}'>{% endif -%}
    	{{ pDate }}</p>
    {% endif %}

    	<ul class='cal37 cal37_calendar {{otherCss}}' >
    	{% for occurrence in occurrences %}
    		{% set atLeastOne = 1 %}}
    		{% set entry = entries[occurrence.entryId] %}
    		{% set category = categories[occurrence.entryId] %}
    		<li>{{occurrence.updateCheckbox}}<a href='{{entry.url}}'>{{occurrence.time}} {{occurrence.program}}</a></li>
    	{% endfor %}
    	</ul>
    	{% if atLeastOne is defined %}<br>{% endif %}

## Optimizing

We all want this to be snappy and not sluggish, so Calendar37 will query the events just once per whole calendar, and provide an array of Craft Entries to your Twig template.  If you want your Twig template to access related things like Craft Categories, etc, there (WILL BE SOON) a plugin setting whereby you tell us the field in the Entry, and Calendar37 provides an array to your Twig template.