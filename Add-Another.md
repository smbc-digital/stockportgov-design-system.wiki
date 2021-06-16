# Add Another
There are the following classes added :
* append the class `smbc-add-another--fieldset`
* append the class  `smbc-add-another--legend`
* append the class  `smbc-button__remove--add-another`

These classes changes:
* `position, top , right` for remove button
* `position` for fieldset
* `margin-bottom, width and float` for legend

# Implementation example
```html
<fieldset class="smbc-add-another--fieldset govuk-fieldset">
    <legend class="govuk-fieldset__legend smbc-add-another--legend govuk-fieldset__legend--m">
        Person
    </legend>
    <button data-prevent-double-click="true" class="govuk-button govuk-button--secondary smbc-button__remove--add-another" id="remove-0" name="remove-0" 
    data-module="govuk-button">
        Remove
    </button>
    <div class="govuk-form-group ">
      <label class="govuk-label govuk-label--m" for="firstName:0:">
        First name
      </label>
      <input class="govuk-input" id="firstName:0:" maxlength="60" name="firstName:0:" spellcheck="false" type="text" value="michael">
    </div>
</fieldset>
```

# Example

![image](https://user-images.githubusercontent.com/62244533/122215621-553d3d80-cea3-11eb-8b26-913ab946abff.png)