# Add Another
Use the add another component to let users add multiple items of the same thing. 

# Json example
```html
"Elements": [       
        {
          "Type": "AddAnother",
          "Properties": {
            "Label": "Person",
            "QuestionId": "PersonId",
            "Elements": [
              {
                "Type": "Textbox",
                "Properties": {
                  "QuestionId": "firstName",
                  "Label": "First name",
                  "MaxLength": 60,
                  "Spellcheck": false
                }
              },
              {
                "Type": "Textarea",
                "Properties": {
                  "QuestionId": "lastName",
                  "Label": "Last name",
                  "MaxLength": 60,
                  "Spellcheck": false
                }
              },
              {
                "Type": "DateInput",
                "Properties": {
                  "QuestionId": "dateOfBirth",
                  "Label": "Date of birth",
                  "Hint": "For example, 21 07 1998",
                  "Numeric": true
                }
              },
              {
                "Type": "DatePicker",
                "Properties": {
                  "QuestionId": "datePicker",
                  "Label": "Enter a date",
                  "Hint": "For example, 03/06/2021"
                }
              },
              {
                "Type": "TimeInput",
                "Properties": {
                  "QuestionId": "timeInput",
                  "Label": "Time",
                  "Hint": "For example, 08:45am",
                  "ValidationMessageInvalidTime": "Enter a valid time",
                  "MaxLength": "2"
                }
              },
              {
                "Type": "Checkbox",
                "Properties": {
                  "Label": "Select days",
                  "QuestionId": "checkbox",
                  "Hint": "Select all that apply.",
                  "Options": [
                    {
                      "Text": "Sunday",
                      "Value": "sunday"
                    },
                    {
                      "Text": "Tuesday",
                      "Value": "tuesday"
                    },
                    {
                      "Text": "Friday",
                      "Value": "friday"
                    }
                  ]
                }
              },
              {
                "Type": "radio",
                "Properties": {
                  "Label": "Select a day",
                  "QuestionId": "day",
                  "Options": [
                    {
                      "Text": "Sunday",
                      "Value": "sunday"
                    },
                    {
                      "Text": "Tuesday",
                      "Value": "tuesday"
                    },
                    {
                      "Text": "Friday",
                      "Value": "friday"
                    }
                  ]
                }
              }
            ]
          }
        },
        {
          "Type": "P",
          "Properties": {
            "Text": "Have you added everyone?"
          }
        },
        {
          "Type": "Button",
          "Properties": {
            "ButtonId": "continue"
          }
        }
      ],
```

# Example

![image](https://user-images.githubusercontent.com/62244533/122215621-553d3d80-cea3-11eb-8b26-913ab946abff.png)