Tega’s Kitchen Menu
Tega’s Kitchen is a fictional Nigerian restaurant serving Nigerian and continental dishes. This beginner HTML5 project presents its menu on a single page. Diners can browse three courses, read a short description of each dish and find a reservations link at the bottom.

The exercise focuses on how HTML gives content structure. The browser supplies the default typography, spacing and list markers. No CSS, JavaScript, external libraries or build tools are required.
Preview the menu
1. Download and extract the repository, or open your existing htmlproject folder.
2. Double-click index.html to open it in a browser such as Safari, Chrome or Firefox.
3. To make changes, open the same file in a text editor, save your edits and refresh the browser.
On macOS, you can also run open index.html from a terminal in the project folder.
Project files
File	Purpose
index.html	The menu page, including its title, course headings, dish descriptions and reservations link.
README.md	Project overview, preview instructions and checks for the finished page.
The assignment calls for a placeholder link to contact.html. That page is outside the project scope, so following the link may display a file-not-found message. The menu does not collect or submit reservations.
Menu structure
Each course has its own heading and unordered list. The menu requires at least three dishes per course, for a minimum of nine dishes overall. The examples below illustrate one possible selection.
Course	Example dishes
Appetizers	Beef suya skewers, peppered snails, Caprese salad
Main Courses	Smoky jollof rice with chicken, egusi soup with pounded yam, grilled salmon
Desserts	Coconut candy, puff-puff with cinnamon sugar, chocolate fondue
How the HTML works
- Document settings — <!DOCTYPE html> declares HTML5. The lang="en" attribute identifies English as the page language. UTF-8 supports characters such as the apostrophe in “Tega’s”, and the viewport setting tells mobile browsers to use the device width.
- Page identity — <title> sets the browser tab label. A single <h1> displays Tega’s Kitchen Menu on the page.
- Course headings — Three <h2> elements give the courses equal importance and help readers navigate by heading.
- Dish lists — Each <ul> groups dishes within a course. An unordered list works well because diners can choose dishes in any order.
- Dish details — Each <li> contains a name in <strong> and a description in <p>. Keeping both inside the same list item makes their relationship clear.
Add a dish
Find the course you want to update in index.html. Insert a new list item immediately before that course’s closing </ul> tag. For example, to add an appetizer, use the following markup.
<li>
  <strong>Plantain Cups</strong>
  <p>Crisp plantain cups filled with peppered chicken and topped with fresh spring onions.</p>
</li>
Save and refresh the page. The new dish should appear with one bullet, with its description directly below the name. If the description appears as a separate bullet, check that the paragraph sits inside the same <li> as the name.
Check the page before submission
- [ ] The browser tab and visible main heading both read “Tega’s Kitchen Menu”.
- [ ] The page has one <h1> and three <h2> headings named Appetizers, Main Courses and Desserts.
- [ ] Each course has its own <ul> with at least three distinct dishes.
- [ ] Every dish has a bold name and a brief description within the same list item.
- [ ] The final link reads “Contact us for reservations” and its href is contact.html.
- [ ] Pressing Tab moves focus to the reservations link.
- [ ] The text stays readable when the browser window is narrow.
- [ ] The HTML passes the W3C HTML Checker without errors. Use the file upload option to check a local copy.
