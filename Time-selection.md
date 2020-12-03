# Time Selection

The time selection component should be paired with the calendar component when needed.

## How it works

When using the time selection component, you should:

* default to the ‘Morning’ tab if there are both morning and afternoon times available

* default to the ‘Afternoon’ tab if there are no morning times available

## Example implementation

```html
<div class="smbc-time-of-day govuk-!-padding-top-6">
                        <div class="govuk-grid-column-one-half govuk-!-padding-0">
                            <input type='radio' value='morning' name='time-of-day' id='morning'/>
                            <label class="smbc-tab smbc-tab__right smbc-tab-label govuk-!-margin-right-2 govuk-!-padding-bottom-6 govuk-body govuk-!-font-weight-bold govuk-!-font-size-20 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='morning'>Morning</label>                        
                        </div>
                        <div class="govuk-grid-column-one-half govuk-!-padding-0">
                            <input type='radio' value='afternoon' name='time-of-day'  id='afternoon'/>
                            <label class="smbc-tab smbc-tab__left smbc-tab-label govuk-!-margin-left-2 govuk-!-padding-bottom-6 govuk-body govuk-!-font-weight-bold govuk-!-font-size-20 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='afternoon'>Afternoon</label>            
                        </div>
                    </div>
                         
                    <div class="smbc-time-selection govuk-!-margin-bottom-2 govuk-!-margin-top-6">
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4">
                            <input type='radio' value='8:00am' name='time' id='8:00am'/>
                            <label class="smbc-time smbc-time__1 govuk-body govuk-!-font-weight-bold govuk-!-font-size-18 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='8:00am'>8:00am</label>
                        </div>
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4">
                            <input type='radio' value='9:30am' name='time' id='9:30am'/>
                            <label class="smbc-time smbc-time__2 govuk-body govuk-!-font-weight-bold govuk-!-font-size-18 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='9:30am'>9:30am</label>                
                        </div>
                        
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4">
                            <input type='radio' value='10am' name='time' id='10am'/>
                            <label class="smbc-time smbc-time__3 govuk-body govuk-!-font-weight-bold govuk-!-font-size-18 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='10am'>10am</label>
                        </div>
                     
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4">
                            <input type='radio' value='10:30am' name='time' id='10:30am'/>
                            <label class="smbc-time smbc-time__1 govuk-body govuk-!-font-weight-bold govuk-!-font-size-18 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='10:30am'>10:30am</label>
                        </div>
            
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4">
                            <input type='radio' value='11am' name='time' id='11am'/>
                            <label class="smbc-time smbc-time__2 govuk-body govuk-!-font-weight-bold govuk-!-font-size-18 govuk-!-margin-bottom-0 govuk-!-margin-top-0" for='11am'>11am</label>
                        </div>
                        <div class="govuk-grid-column-one-third govuk-!-padding-0 govuk-!-padding-bottom-4"></div>       
                    </div>    
```

## Time of day (Morning or Afternoon)

![time_of_day](https://user-images.githubusercontent.com/62244533/100992261-e07c6480-354b-11eb-9fd9-864e49a4413a.JPG)


## Selected time of day / hover state

![time_of_day_am](https://user-images.githubusercontent.com/62244533/100993517-6b119380-354d-11eb-91a1-47c4f054cb8b.JPG)

## Selected time

![time](https://user-images.githubusercontent.com/62244533/100993010-c2633400-354c-11eb-9dd1-9cd616085aef.JPG)