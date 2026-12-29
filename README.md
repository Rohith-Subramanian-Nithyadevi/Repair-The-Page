# Repair The Page

A Cognizance club challenge: take a broken real estate landing page and make it work again.

Open `index.html` in a browser to see the repaired page. There is nothing to install.

## What was repaired

| Problem | Fix |
|---|---|
| Menu links went to the wrong sections, and Contact went nowhere useful | Each link now opens its own section |
| The script ran before the page existed, so the mobile menu never worked | Moved to `assets/js/script.js`, loaded at the end of the page |
| The hero image shrank to a tenth of its size on hover | It now grows slightly |
| Colours, class names and variables in the stylesheet did not match the page or the style guide, so the layout fell apart | Matched to `style-guide.md`; layout, header, call to action and footer restored |
| Text flashed through rainbow colours | Animation removed |
| Invalid dates, a broken tag and spelling mistakes | Corrected |
| Placeholder and unfinished text | Replaced |

## Structure

| Path | Contents |
|---|---|
| `index.html` | The page |
| `assets/css/styles.css` | The stylesheet the page uses |
| `assets/js/script.js` | Mobile menu and sticky header |
| `assets/images/` | Images |
| `style-guide.md`, `index.txt` | Reference material for the challenge |
| `styles.css` | A second stylesheet that came with the challenge; the page does not use it |

The original template is by codewithsadee. Icons are from [Ionicons](https://ionic.io/ionicons).
