Article coming to explain DOM and the difference with using Virtual DOM.

Document Object Management (DOM) is an important metric in the performance evaluation of each of the frameworks. As we have already discussed, the DOM organizes the HTML, XML documents in the form of a tree. 

In Angular apps, a real DOM is used, which means the whole tree structure is refreshed when a single change is made. This makes the process slower. 

However, React uses a Virtual DOM, which allows the developers to make changes to the tree without the need to update the entire tree.