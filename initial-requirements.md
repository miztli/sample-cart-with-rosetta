# Cart service with rosetta

This is a sample cart application that will allow you to shop products. 

The shop will initially consist of 4 pages:

### Home page
Where the user lands. Display products from the catalog with attributes: images, category, name, description, ranking and price.
- You should be able to add any of these products to the cart.

### Product details page
Describes a product in detail: images, category, name, ranking, description, price, other properties such as: color and sizes.
- You should be able to: increase the product quantity and add to the product to cart.

### Cart page
List the products in the cart and provides a pre-order summary. 
- Every item in the cart should display the product image, name, description, price, quantity and remove icon.
- You should be able to: increase the quantity and remove the product entirely from the cart.
- The summary section should display subtotal and total. 
- You should be able to submit the order from this page.

### Order details page
Describes your order in detail
- Display order number.
- Describes every purchased item: product image, name, description, price, quantity.
- Display order subtotal and total.

## Main goal
Understand how everything builds together as a software engineer starting the AI journey.

### Tech stack

- AI Agents and subagents
- Rosetta framework
- Figma
- Micro frontends
- next.js
- node.js
- springboot
- postgres

The initial proposal is to leverage AI tools: Claude + Rosetta as build tool foundation.

Then,
1. Building the frontend using micro frontends + next.js + figma in order to understand how they work and integrate together.
2. BFF layer as middleware between the front end and the BE services.
3. BE layer that handles all data processing java 21 + springboot + postgres + temporal.io