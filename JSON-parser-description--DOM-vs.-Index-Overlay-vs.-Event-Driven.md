The usual basic approach for JSON parsing (creating a DOM):

* Parse the input JSON string character by character.
* Identify the different types of JSON objects (arrays, objects, strings, numbers, booleans, null) and their respective syntax rules.
* Use a stack or recursively walk the JSON characters to keep track of the current level of nested objects, and store the parsed data in a structured data format (e.g., a hash table or linked list).
* Handle errors and invalid input (e.g., incorrect syntax, unexpected characters).
* Return the parsed data structure.

An index overlay approach to JSON Parsing:

* Parse the input JSON string character by character.
* Identify the different types of JSON objects (arrays, objects, strings, numbers, booleans, null) and their respective syntax rules.
* Use a stack to keep or recursively walk the JSON characters track of the current level of nested objects and store the unparsed data in an Index overlay data format (e.g., array or flat list of tokens that keep track of start position, end position, and token type).
* Handle errors and invalid input (e.g., incorrect syntax, unexpected characters).
* Return a lazy version of the parsed data structure (e.g., a hash table or linked list) where the final parse happens when a subelement is requested.


An event-based approach to JSON Parsing:

* Parse the input JSON string character by character.
* Identify the different types of JSON objects (arrays, objects, strings, numbers, booleans, null) and their respective syntax rules.
* Use a stack or recursively walk the JSON characters to keep track of the current level of nested objects and store the unparsed data in and issue events like START_ARRAY, START_OBJECT, START_OBJECT_ATTRIBUTE, END_ARRAY, etc. The events should have the index location and access to the buffer at that index range. 
* Handle errors and invalid input (e.g., incorrect syntax, unexpected characters).
* Return nothing because you instead issue events. 

Comparing an event-based approach to building a full DOM or doing an index overlay is like comparing a car (DOM and index overlay) to an engine. 



