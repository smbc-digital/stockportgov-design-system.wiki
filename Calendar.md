# Calendar

Calendar is not covered within the GOVUK Design System. The calendar component should be used in forms that provide a booking service, such as an appointment, a trip or a test.

## Example implementation

```html
<thead class="smbc-calendar-border">
                            <tr>
                                <th colspan=2>
                                    <button class="smbc-chevron-button smbc-chevron-button__left"><span class="govuk-!-font-weight-bold"><</span></button>
                                </th>
                                <th colspan=3>
                                    <p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-24 govuk-!-margin-bottom-0 govuk-!-margin-top-0">March 2021</p>
                                </th>
                                <th colspan=2>
                                    <button class="smbc-chevron-button smbc-chevron-button__right"><span class="govuk-!-font-weight-bold">></span></button>
                                </th>
                            </tr>
                        </thead>
                        <tbody class="smbc-calendar-body">
                            <div class="smbc-calendar-body-border">
                                <tr>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">M</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">T</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">W</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">T</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">F</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">S</p></th>
                                    <th class="smbc-calendar-cell smbc-calendar-weekdays"><p class="govuk-body govuk-!-font-weight-bold govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">S</p></th>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="1" name="date" />
                                        <label for="1" class="smbc-body govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">1</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="2" name="date" />
                                        <label for="2" class="smbc-body govuk-!-font-size-16 govuk-!-margin-bottom-0 govuk-!-margin-top-0">2</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="3" name="date" />
                                        <label for="3" class="smbc-body govuk-!-margin-bottom-0">3</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="4" name="date" />
                                        <label for="4" class="smbc-body govuk-!-margin-bottom-0">4</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="5" name="date" />
                                        <label for="5" class="smbc-body govuk-!-margin-bottom-0">5</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">6</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">7</span>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="8" name="date" />
                                        <label for="8" class="smbc-body govuk-!-margin-bottom-0">8</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="9" name="date" />
                                        <label for="9" class="smbc-body govuk-!-margin-bottom-0">9</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="10" name="date" />
                                        <label for="10" class="smbc-body govuk-!-margin-bottom-0">10</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="11" name="date" />
                                        <label for="11" class="smbc-body govuk-!-margin-bottom-0">11</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="12" name="date" />
                                        <label for="12" class="smbc-body govuk-!-margin-bottom-0">12</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">13</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">14</span>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="15" name="date" />
                                        <label for="15" class="smbc-body govuk-!-margin-bottom-0">15</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">16</span>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="17" name="date" />
                                        <label for="17" class="smbc-body govuk-!-margin-bottom-0">17</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">18</span>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="19" name="date" />
                                        <label for="19" class="smbc-body govuk-!-margin-bottom-0">19</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">20</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">21</span>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">22</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">23</span>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="24" name="date" />
                                        <label for="24" class="smbc-body govuk-!-margin-bottom-0">24</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="25" name="date" />
                                        <label for="25" class="smbc-body govuk-!-margin-bottom-0">25</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">26</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">27</span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="smbc-body govuk-!-margin-bottom-0">28</span>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="29" name="date" />
                                        <label for="29" class="smbc-body govuk-!-margin-bottom-0">29</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="30" name="date" />
                                        <label for="30" class="smbc-body govuk-!-margin-bottom-0">30</label>
                                    </td>
                                    <td class="smbc-calendar-cell">
                                        <input type="radio" id="31" name="date" />
                                        <label for="31" class="smbc-body govuk-!-margin-bottom-0">31</label>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                    <td class="smbc-calendar-cell smbc-date-disabled">
                                        <span class="govuk-!-margin-bottom-0"></span>
                                    </td>
                                </tr>
                            </div>
                        </tbody>
                    </table>
```

**Selected date**

![Screenshot 2020-11-13 at 13 43 04](https://user-images.githubusercontent.com/60506937/99078520-6b55e900-25b6-11eb-8897-4006640a0c3e.png)

**Hover state**

![image](https://user-images.githubusercontent.com/60506937/99078840-f6cf7a00-25b6-11eb-9c79-64b8f923f2c8.png)