## Sections that deal with Accessibility, by design

- [No JS - JavaScript not enabled in a browser](#javascript-not-enabled-in-a-browser)

***


### JavaScript not enabled in a browser

- **Hide Elements when JavaScript is not enabled in a browser**

  You can use a class "smbc-accessibility__nojs--hidden" to ensure a html element remains hidden when JavaScript is not enabled within a browser.
  The Accesibility.js Core module will remove this class, when/if JavaScript is enabled.

  _** Caveat : Janky experience possible on slow network connections, as element is has property "display: none;" by default. **_