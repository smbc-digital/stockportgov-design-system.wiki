# Calendar

## JS modules
There is an associated JS module which handles showing/hiding the time element based on the selected day from the calendar. This works by ataching a data-module attribute to the parent div of smbc-calendar so it has access to smbc-calendar as well as the smbc-time. 
```
data-module="smbc-calendar"
```
This data module works by using the `data-aria-controls` on the `smbc-calendar__input` radio input to show and hide the related time for the selected day. The value of `data-aria-controls` is the id for the time section div for that day. When the input is selected, the JS will find the div by the `data-aria-controls` and make this visible and all other days time hidden.

---

Calendar is not covered within the GOVUK Design System. The calendar component should be used in forms that provide a booking service, such as an appointment, a trip or a test.

## Example implementation with left and right chevrons

```html
<div class="smbc-calendar">
    <div class="smbc-calendar__header">
        <button class="smbc-calendar__header__button">
            <span class="smbc-calendar__header__chevron smbc-calendar__header__chevron--left"></span>
        </button>
        <p class="smbc-body smbc-calendar__header__text">March 2021</p>
        <button class="smbc-calendar__header__button">
            <span class="smbc-calendar__header__chevron smbc-calendar__header__chevron--right"></span>
        </button>
    </div>
    <table class="smbc-calendar__body">
        <tbody>
            <tr>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">M</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">T</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">W</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">T</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">F</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">S</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">S</p></th>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="1" name="date" />
                    <label class="smbc-calendar__label" for="1">1</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="2" name="date" />
                    <label class="smbc-calendar__label" for="2">2</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="3" name="date" />
                    <label class="smbc-calendar__label" for="3">3</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="4" name="date" />
                    <label class="smbc-calendar__label" for="4">4</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="5" name="date" />
                    <label class="smbc-calendar__label" for="5">5</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">6</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">7</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="8" name="date" />
                    <label class="smbc-calendar__label" for="8">8</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="9" name="date" />
                    <label class="smbc-calendar__label" for="9">9</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input class="smbc-calendar__input" type="radio" id="10" name="date" />
                    <label class="smbc-calendar__label" for="10">10</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="11" name="date" />
                    <label class="smbc-calendar__label" for="11">11</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="12" name="date" />
                    <label class="smbc-calendar__label" for="12">12</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">13</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">14</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="15" name="date" />
                    <label class="smbc-calendar__label" for="15">15</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">16</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="17" name="date" />
                    <label class="smbc-calendar__label" for="17">17</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">18</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="19" name="date" />
                    <label class="smbc-calendar__label" for="19">19</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">20</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">21</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">22</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">23</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="24" name="date" />
                    <label class="smbc-calendar__label" for="24">24</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="25" name="date" />
                    <label class="smbc-calendar__label" for="25">25</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">26</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">27</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">28</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="29" name="date" />
                    <label class="smbc-calendar__label" for="29">29</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="30" name="date" />
                    <label class="smbc-calendar__label" for="30">30</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="31" name="date" />
                    <label class="smbc-calendar__label" for="31">31</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
            </tr>
        </tbody>
    </table>
</div>
```

## Example implementation with only right chevron

```html
<div class="smbc-calendar">
    <div class="smbc-calendar__header">
        <div class="smbc-calendar__header__button smbc-calendar__header__button--disabled"></div>
        <p class="smbc-body smbc-calendar__header__text">March 2021</p>
        <button class="smbc-calendar__header__button">
            <span class="smbc-calendar__header__chevron smbc-calendar__header__chevron--right"></span>
        </button>
    </div>
    <table class="smbc-calendar__body">
        <tbody>
            <tr>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">M</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">T</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">W</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">T</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">F</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">S</p></th>
                <th class="smbc-calendar__weekdays"><p class="smbc-calendar__weekdays__text">S</p></th>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="1" name="date" />
                    <label class="smbc-calendar__label" for="1">1</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="2" name="date" />
                    <label class="smbc-calendar__label" for="2">2</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="3" name="date" />
                    <label class="smbc-calendar__label" for="3">3</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="4" name="date" />
                    <label class="smbc-calendar__label" for="4">4</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="5" name="date" />
                    <label class="smbc-calendar__label" for="5">5</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">6</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">7</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="8" name="date" />
                    <label class="smbc-calendar__label" for="8">8</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="9" name="date" />
                    <label class="smbc-calendar__label" for="9">9</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="10" name="date" />
                    <label class="smbc-calendar__label" for="10">10</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="11" name="date" />
                    <label class="smbc-calendar__label" for="11">11</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="12" name="date" />
                    <label class="smbc-calendar__label" for="12">12</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">13</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">14</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="15" name="date" />
                    <label class="smbc-calendar__label" for="15">15</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">16</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="17" name="date" />
                    <label class="smbc-calendar__label" for="17">17</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">18</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="19" name="date" />
                    <label class="smbc-calendar__label" for="19">19</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">20</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">21</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">22</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">23</span>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="24" name="date" />
                    <label class="smbc-calendar__label" for="24">24</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="25" name="date" />
                    <label class="smbc-calendar__label" for="25">25</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">26</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">27</span>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled">
                    <span class="smbc-calendar__label smbc-calendar__label--disabled">28</span>
                </td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="29" name="date" />
                    <label class="smbc-calendar__label" for="29">29</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="30" name="date" />
                    <label class="smbc-calendar__label" for="30">30</label>
                </td>
                <td class="smbc-calendar__cell">
                    <input data-aria-controls="smbc-time-div" class="smbc-calendar__input" type="radio" id="31" name="date" />
                    <label class="smbc-calendar__label" for="31">31</label>
                </td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
            </tr>
            <tr>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
                <td class="smbc-calendar__cell smbc-calendar__cell--disabled"></td>
            </tr>
        </tbody>
    </table>
</div>
```

## Chevron hover state (desktop)

[[/images/Calendar/chevron-hover-state.jpg|Chevron hover state]]

## One chevron only

[[/images/Calendar/one-chevron.jpg|Right chevron only]]

## Selected date

[[/images/Calendar/selected-date.jpg|Selected date]]

## Hover state

[[/images/Calendar/hover-state.jpg|Hover state]]