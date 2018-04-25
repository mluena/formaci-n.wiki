**Type Selector** - Select elements by their type. A - Selects all elements of type A.
**#id **- Select elements with an ID
You can also combine the ID selector with the type selector.
**Descendant Selector** - Select an element inside another element. A B - Selects all B inside of A. B is called a descendant because it is inside of another element.

**#id A** - You can combine any selector with the descendent selector.

**Class Selector** - Select elements by their class. .classname - selects all elements with that class attribute. Elements can only have one ID, but many classes.

**A.className** - You can combine the class selector with other selectors, like the type selector.

**A, B** - Combine, selectors, with... commas! This selects all A and B elements.

**(*)**  - **The Universal Selector** - select everything!

 A * - **Combine the Universal Selector**. This selects all elements inside of A.

**Adjacent Sibling Selector** - Select an element that directly follows another element. A + B - Selects all B elements that directly follow A. Elements that follow one another are called siblings. They're on the same level, or depth.

**General Sibling Selector** - Select elements that follows another element. A ~ B. This is like the Adjacent Selector (A + B) except it gets all of the following elements instead of one.

**Child Selector** - Select direct children of an element. A > B. A child element is any element that is nested directly in another element. Elements that are nested deeper than that are called descendant elements.

**First Child Pseudo-selector** - :first-child. Select a first child element inside of another element. A child element is any element that is directly nested in another element. You can combine this pseudo-selector with other selectors.

**Only Child Pseudo-selector** - :only-child. Select an element that is the only element inside of another one.

**Last Child Pseudo-selector** - :last-child - Select the last element inside of another element

**Nth Child Pseudo-selector** - :nth-child(A) - Select an element by its order in another element, selects the nth (Ex: 1st, 3rd, 12th etc.) child element in another element.

**Nth Last Child Selector** - :nth-last-child(A) - Select an element by its order in another element, counting from the back

**First of Type Selector** - :first-of-type - Select the first element of a specific type

**Nth of Type Selector** - :nth-of-type(A) - Selects the first element of that type within another element.

**Nth-of-type Selector with Formula** - :nth-of-type(An+B) - Selects every nth element, starting the count at a specific instance of that element.

**Only of Type Selector** - :only-of-type - Selects the only element of its type within another element.

**Last of Type Selector** - :last-of-type - Select the last element of a specific type

**Empty Selector** - :empty - Select elements that don't have children

**Negation Pseudo-class** - :not(X) - Select all elements that don't match the negation selector

**Attribute Selector** - [attribute] - Select all elements that have a specific attribute

Attributes appear inside the opening tag of an element. An attribute does not always have a value, it can be blank!

**Attribute Selector** - A[attribute] - Combine the attribute selector with another selector (like the tag name selector) by adding it to the end.

**Attribute Value Selector** - [attribute="value"] - Select all elements that have a specific attribute value. Attribute selectors are case sensitive, each character must match exactly.

**Attribute Starts With Selector** - [attribute^="value"] - Select all elements with an attribute value that starts with specific characters

Examples
.toy[category^="Swim"] selects elements with class toy and either category="Swimwear or category="Swimming".

**Attribute Ends With Selector** - [attribute$="value"] - Select all elements with an attribute value that ends with specific characters

**Attribute Wildcard Selector** - [attribute*="value"] - Select all elements with an attribute value that contains specific characters anywhere
