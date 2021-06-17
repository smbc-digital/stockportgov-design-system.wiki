# Add Another
There are the following classes added :
* append the class `govuk-!-margin-bottom-9`
* append the class  `smbc-!-align-left`

These classes changes:
* `text-align` for remove button
* `margin-bottom` for remove button

# Implementation example
```html
<fieldset class=" govuk-fieldset">
    <legend class="govuk-fieldset__legend govuk-fieldset__legend--m">
        Person
    </legend>
    <div class="govuk-form-group ">
        <label class="govuk-label govuk-label--m" for="firstName:1:">
            First name
        </label>
        <input class="govuk-input" id="firstName:1:" maxlength="60" name="firstName:1:" spellcheck="false" type="text" value="i">
   </div>
<button data-prevent-double-click="true" class="govuk-button smbc-button--link smbc-!-align-left govuk-!-margin-bottom-9" id="remove-1" name="remove-1" data-module="govuk-button">
    Remove
</button>
</fieldset>
```

# Example

![image](https://user-images.githubusercontent.com/62244533/122215621-553d3d80-cea3-11eb-8b26-913ab946abff.png)