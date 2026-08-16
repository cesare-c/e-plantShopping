# Final Project: Paradise Nursery Shopping Application



## Introduction

In this final project, you will create a shopping cart application for an online plant shop that offers a variety of house plants.

The **Paradise Nursery** shopping cart features will include:

* A landing page with a button linking to the product listing page.
* A navigation bar with links to the landing, product listing, and shopping cart pages.
* A card for each plant that showcases:

  * Plant image
  * Plant name
  * Description
  * Cost
  * **Add to Cart** button
* A minimum of two sections describing the plants in that section. For example:

  * "Aromatic Plants"
  * "Medicinal Plants"
* A cart page that displays the products in the cart.
* The cart should have a card for each type of plant in the cart. Each card should include:

  * Thumbnail
  * Unit cost
  * Cost for all plants of that type
  * Buttons to increase and decrease the quantity
  * **Delete** button
* **Continue Shopping** and **Checkout** buttons.

You will apply the knowledge and skills gained from the practice project to implement dynamic functionalities in the final project. Therefore, it is recommended to complete the practice project before attempting the final project.

For example, features such as displaying the cart quantity in the navbar icon and updating the total cost when the user changes the item quantity will be part of the final project.

## Note

1. Please ensure that all your files are updated and pushed to the public GitHub repository and that your deployed URL is live and publicly accessible.

2. As mentioned in the *Final Project Overview*, you can submit your project deliverables through either:

   * **Option 1: AI-Graded Submission and Evaluation**
   * **Option 2: Peer-Graded Submission and Evaluation**

3. ### Option 1: AI-Graded Submission and Evaluation

   Submit the **public GitHub repository URLs** for the following project files:

   * `README.md`
   * `AboutUs.jsx`
   * `App.css`
   * `App.jsx`
   * `CartSlice.jsx`
   * `ProductList.jsx`
   * `CartItem.jsx`

   Your project code must be stored in a **public GitHub repository named** `e-plantShopping`.

4. ### Option 2: Peer-Graded Submission and Evaluation

   Submit the **deployed application URL** and the **public GitHub repository URL** for peer evaluation.

   When you deploy, make a note of the **live application URL**.

   Please ensure:

   * All project files are **committed and pushed** before submission.
   * Your application is **deployed** and the **live URL** is available.
   * You may host your app using **GitHub Pages** or any other hosting platform of your choice.

## Learning Objectives

After completing this lab, you will be able to:

* **React Components:** Create functional React components using component composition and nesting.
* **State Management with Hooks:** Implement React Hooks, specifically the `useState` and `useEffect` hooks. You will manage component-level state using hooks to control the visibility of elements.
* **Redux Integration:** Integrate Redux within an application using Redux concepts like actions, reducers, and the store.
* **Rendering Dynamic Data:** Dynamically render data fetched from an array of objects into the UI. You will map over arrays to generate lists of components.
* **Handling Events and Conditional Rendering:** Handle user events such as button selection and trigger corresponding actions.

## Prerequisites

* Basic knowledge of GitHub and your own GitHub account.
* Understanding of React function components, props, hooks, and React Redux Toolkit.
* A web browser with a console, such as Chrome DevTools or Firefox Console.
* It is mandatory to complete the Practice Project.

---

# Setting Up Your Environment in GitHub

## 1. Fork the Repository

You need to fork the GitHub repository for your React application. The GitHub repository containing the skeleton code for this project is:

* [https://github.com/ibm-developer-skills-network/e-plantShopping.git](https://github.com/ibm-developer-skills-network/e-plantShopping.git?utm_source=chatgpt.com)

Please use the **same repository name** when creating your fork.

After following the link above, click the **Fork** button.

## 2. Repository Layout

This repository contains the basic layout of the React application for this project.

## 3. Save Your Work

You will use this forked repository to push your latest code and keep a record of the work you do.

Periodically save all your files. Your files must be saved before performing Git commands.

## 4. Update Your GitHub Repository

Perform the following Git commands to update changes from your application folder to your GitHub repository:

```bash
git add
git commit
git push
```

These commands allow you to properly manage and save your code changes.

## 5. Deploy Your Application

As part of the **peer review project** (if you choose this option), you will need to deploy your app so your peers can review the UI.

You can review the following instructions for assistance with GitHub and React application deployment:

[GitHub and React Application Deployment Instructions](https://cf-courses-data.static.labs.skills.network/IBMSkillsNetwork-CD0210EN-Coursera/labs/v2/m1/Setting_up_the_environment.md.html?utm_source=chatgpt.com)

## Resuming Work on the Project

If you've logged out and want to resume work on the project, clone the forked repository where you previously pushed your code.

After cloning the repository, you can use:

```bash
git push origin
```

You do **not** need to execute `git remote add ...` again because the remote repository is already configured.

---

# Create Your React Project

## 1. Open a Terminal

If you do not have an open terminal:

1. Select the **Terminal** tab at the top-right of the window.
2. Select **New Terminal**.

## 2. Clone the Forked Repository

Clone your forked repository by replacing `<forked-repo-link>` with your own repository link:

```bash
git clone <forked-repo-link>
```

> **Note:** Keep the original repository name `e-plantShopping`.

## 3. Verify the Application Name

Make sure your application name matches your project.

## 4. Check the Folder Structure

After cloning the repository, you will see the folder structure for the React application.

## 5. Enter the Application Folder

Run the following command to enter the application folder:

```bash
cd e-plantShopping
```

## 6. Install Dependencies and Run the Application

### Install the Required Packages

Run the following command in the terminal and press **Enter**:

```bash
npm install
```

### Start the Application

Run the following command to start the application:

```bash
npm run preview
```

The application will run on **port 4173**.

## 7. View the React Application

To view your React application:

1. Click the **Skills Network** icon on the left panel.
2. This will open the **Skills Network Toolbox**.
3. Click **Launch Application**.
4. Enter **4173** in the **Application Port** field.
5. Launch the application.

## 8. Verify the Landing Page

The output should display the landing page with the provided background picture.

## 9. Verify the Get Started Button

Click the **Get Started** button.

You should see the application layout with a navigation bar featuring a green background.

## 10. Verify the Navigation Bar

The navigation bar contains three links:

* **Paradise Nursery** — Takes you back to the application's landing page.
* **Plants** — Navigates to the page containing information about the plants.
* **Cart icon** — Navigates to the shopping cart section.

## 11. Verify the Cart

Click the **Cart icon**.

The shopping cart section should be displayed according to the provided screenshot.

## Complete the Required Tasks

Complete the required tasks explained on the following pages.

You will be assessed based on these tasks.

---

# Updating the README.md File

Open the `README.md` file in your GitHub repository.

The file must include the repository name **`e-plantShopping`** in its contents.

You can also include:

* The project name
* A brief overview of your application

> **Note:** Make sure the `README.md` file includes the repository name `e-plantShopping`.

Save your changes and push the updated code to your GitHub repository.

> **Note:** This step can be skipped if you choose to proceed with the **Peer-Graded Assignment**.

---

# Task 1: ProductList Component Layout

The product page will allow users to shop for the different plants you sell. Each plant will be displayed on its own **card**, with its related data stored in the plant object.

The plant objects are stored in an array. Follow the steps below to implement the `ProductList` component.

## 1. Display the Plant Array

Navigate to the `ProductList.jsx` component.

You will find an array named `plantsArray` containing the plant details.

Each plant object contains:

* Category
* Name
* Image URL
* Description
* Cost

## 2. Display Plant Details

Display the plant details inside a `<div>` with the class name **`product-grid`**.

* Use array methods to map over the plant array.
* Use the `map()` method to iterate through the array.
* Render each plant's details on the page, including:

  * Name
  * Image
  * Description
  * Cost

## 3. Display an Add to Cart Button

Add an **Add to Cart** button for each plant.

Use the following structure:

```jsx
{plantsArray.map((category, index) => ( // Loop through each category in plantsArray

  <div key={index}> {/* Unique key for each category div */}

    <h1>
      <div>{category.category}</div> {/* Display the category name */}
    </h1>

    <div className="product-list"> {/* Container for the list of plant cards */}

      {category.plants.map((plant, plantIndex) => ( // Loop through each plant in the current category

        <div className="product-card" key={plantIndex}> {/* Unique key for each plant card */}

          <img
            className="product-image"
            src={plant.image} // Display the plant image
            alt={plant.name} // Alt text for accessibility
          />

          <div className="product-title">{plant.name}</div>
          {/* Display plant name */}

          {/* Display other plant details like description and cost */}

          <div className="product-description">
            {plant.description}
          </div>
          {/* Display plant description */}

          <div className="product-cost">${plant.cost}</div>
          {/* Display plant cost */}

          <button
            className="product-button"
            onClick={() => handleAddToCart(plant)}
          >
            Add to Cart
          </button>

        </div>
      ))}

    </div>

  </div>

))}
```

Include the above code within the element with the class name **`product-grid`**.

## 4. Create the `addedToCart` State

Create a variable named `addedToCart` for state management using the **`useState`** hook.

This state will track which products have been added to the cart.

```jsx
const [addedToCart, setAddedToCart] = useState({});
```

## 5. Add to Cart Functionality

Create a `handleAddToCart` function to implement the functionality for adding a plant to the cart when the user selects the **Add to Cart** button.

The function should:

1. Accept one parameter containing the selected plant's information.
2. Dispatch the selected plant to the `addItem` action in `CartSlice`.
3. Update the `addedToCart` state to reflect that the product has been added.
4. Use the product name as the key and `true` as its value.

```jsx
const handleAddToCart = (product) => {
  dispatch(addItem(product)); // Dispatch the action to add the product to the cart

  setAddedToCart((prevState) => ({
    ...prevState, // Retain existing entries
    [product.name]: true, // Mark the current product as added
  }));
};
```

> **Note:** Make sure you import the `addItem` reducer from `CartSlice.jsx`.

## 6. Understand `handleAddToCart()`

The `handleAddToCart()` function carries the details of the plant that the user wants to add to the cart.

The selected plant details are then sent to the cart at a global level using `CartSlice.jsx`.

## 7. Save and Push Your Changes

Make sure you save your changes and push your code to your GitHub repository.

```bash
git add .
git commit -m "Implement ProductList component"
git push
```
---

# Task 2: State Management Using Redux

## 1. Review the `CartSlice.jsx` File

You have the basic layout in the `CartSlice.jsx` file.

## 2. Define Reducer Functions

Implement the `reducers` property of the slice to handle:

* Adding items to the cart
* Removing items from the cart
* Updating the quantity of items in the cart

These reducer functions will be called when the user wants to add or remove plants or change the quantity of plants within the `CartItem` component.

### `addItem()`

The `addItem()` reducer adds a new plant item to the `items` array that you initialized previously.

The `addItem()` function should be called when the user selects **Add to Cart** on the plant listing page.

The `handleAddToCart()` function is then called with the selected plant as a parameter. It dispatches the plant details to the `addItem()` reducer function in `CartSlice.jsx`.

```jsx id="l2e0jb"
addItem: (state, action) => {
  const { name, image, cost } = action.payload;

  // Check if the item already exists in the cart by comparing names
  const existingItem = state.items.find(item => item.name === name);

  if (existingItem) {
    // If the item already exists, increase its quantity
    existingItem.quantity++;
  } else {
    // If the item does not exist, add it with a quantity of 1
    state.items.push({
      name,
      image,
      cost,
      quantity: 1
    });
  }
},
```

### `removeItem()`

Complete the `removeItem()` reducer.

This reducer removes an item from the cart based on its name. It is called when the user wants to remove a product from the cart.

```jsx id="4frx2a"
state.items = state.items.filter(item => item.name !== action.payload);
```

### `updateQuantity()`

Complete the `updateQuantity()` reducer.

Start by extracting the item's `name` and `quantity` from the `action.payload`.

Then, find the item in the `state.items` array that matches the extracted name. If the item is found, update its quantity to the new value.

```jsx id="6t5n8r"
const { name, quantity } = action.payload;

// Find the item in the cart that matches the given name
const itemToUpdate = state.items.find(item => item.name === name);

if (itemToUpdate) {
  // Update the item's quantity
  itemToUpdate.quantity = quantity;
}
```

## 3. Handle Actions

Export the action creators:

* `addItem()` — Used in `ProductList.jsx`
* `removeItem()` — Used in `CartItem.jsx`
* `updateQuantity()` — Used in `CartItem.jsx`

Also export the reducer as the default export so it can be used in `store.js`.

A typical export structure is:

```jsx id="p7j5ha"
export const { addItem, removeItem, updateQuantity } = cartSlice.actions;

export default cartSlice.reducer;
```

## 4. Save and Push Your Changes

Make sure you save your changes and push your updated code to your GitHub repository.

```bash id="q6s7qj"
git add .
git commit -m "Implement Redux cart reducers"
git push
```

---

# Task 3: CartItems Component

Next, you will complete the development of the `CartItem.jsx` component, which displays the items held in the shopping cart.

This component provides several functionalities found in a typical shopping cart:

* Calculate the total cost of all items in the cart.
* Calculate the subtotal for each plant type in the cart.
* Continue shopping.
* Increment and decrement the quantity of each plant type.
* Remove a plant type from the cart completely.

You will dispatch the increment, decrement, and quantity update actions from the Redux slice.

When completed, the cart page should display the required shopping cart layout.

## 1. Calculate the Cost of All Items in the Cart

In the `calculateTotalAmount()` function, calculate the total cost of all items in the cart.

One approach is:

1. Initialize a variable named `total` to hold the cumulative sum.
2. Iterate over the `cart` array using `cart.forEach()`.
3. For each item, extract its `quantity` and `cost`.
4. Convert the `cost` string, such as `"$10.00"`, into a number using:

   ```js
   parseFloat(item.cost.substring(1))
   ```
5. Multiply the numeric cost by the item's quantity.
6. Add the resulting value to `total`.
7. After processing all items, return the final `total`.

## 2. Continue Shopping

Users should be able to return to the plant listing page and continue shopping from the shopping cart.

In the `handleContinueShopping()` function, call the `onContinueShopping(e)` function passed from the parent component.

## 3. Checkout

Checkout functionality is not required for this project. However, you may implement it for additional practice.

For now, add the following function to display an alert indicating that checkout functionality will be added later:

```js
const handleCheckoutShopping = (e) => {
  alert('Functionality to be added for future reference');
};
```

## 4. Increment and Decrement Item Quantity

For the `handleIncrement()` and `handleDecrement()` functions, dispatch the `updateQuantity()` reducer from `CartSlice.jsx`.

### Increment Quantity

When the user clicks the increment button, increase the item's quantity by `1`.

Use the item's `name` to identify which item should be updated:

```js
dispatch(
  updateQuantity({
    name: item.name,
    quantity: item.quantity + 1
  })
);
```

### Decrement Quantity

When the user clicks the decrement button:

* If the item's quantity is greater than `1`, dispatch `updateQuantity()` to decrease the quantity by `1`.
* If the quantity would decrease to `0`, dispatch the `removeItem()` action instead.

Example:

```js
if (item.quantity > 1) {
  dispatch(
    updateQuantity({
      name: item.name,
      quantity: item.quantity - 1
    })
  );
} else {
  dispatch(removeItem(item.name));
}
```

The `name` parameter identifies which item's quantity needs to be updated or which item needs to be removed.

## 5. Remove a Plant from the Cart

For the `handleRemove()` function, dispatch the `removeItem()` action to delete the selected plant type from the cart.

```js
dispatch(removeItem(item.name));
```

## 6. Calculate the Item Subtotal

Calculate the total cost for an individual item by multiplying its quantity by its unit price in the `calculateTotalCost()` function.

Because the item's cost is stored as a string such as `"$10.00"`, first extract its numeric value:

```js
const cost = parseFloat(item.cost.substring(1));
```

Then multiply the cost by the item's quantity:

```js
return cost * item.quantity;
```

## Important UI Requirements

Make sure the event handlers update the UI in real time.

When the user changes the quantity of a plant type, the following should update accordingly:

* Individual plant quantity.
* Item subtotal.
* Overall total cost.
* Total number of items displayed in the cart icon.

### Add to Cart Button

After a user clicks **Add to Cart** for a plant:

* The button should become disabled.
* The button should appear grayed out.
* The button label should change from **Add to Cart** to **Added to Cart**.
* The button should remain disabled to indicate that the plant has already been added to the cart.

## 7. Save and Push Your Changes

Make sure you save your changes and push your updated code to your GitHub repository.

```bash
git add .
git commit -m "Implement CartItem component"
git push
```

---

# Task 4: Integrate Redux Functionality in Your Components

## 1. ProductList Component

Initialize the cart state within the Redux store to keep track of the items in the cart.

### Add Products to the Cart

Use the `addItem` action to add selected products to the cart:

```js
dispatch(addItem(product));
```

### Calculate the Total Cart Quantity

Access the Redux store to retrieve and display the total quantity of items currently in the cart.

Use the following function:

```js
const calculateTotalQuantity = () => {
  return CartItems
    ? CartItems.reduce((total, item) => total + item.quantity, 0)
    : 0;
};
```

This function:

1. Checks whether `CartItems` exists.
2. Iterates through all cart items using `reduce()`.
3. Adds the quantity of each item to the running total.
4. Returns `0` if there are no cart items.

## 2. CartItem Component

Use Redux actions to manage the products and quantities in the shopping cart.

### Update Item Quantity

Use the `updateQuantity` action to change the quantity of an item in the cart.

### Add a Product

Use the `addItem` action to add a new product to the cart.

### Remove a Product

Use the `removeItem` action to completely delete an item from the cart:

```js
dispatch(removeItem(item.name));
```

## Save and Push Your Changes

Make sure you save all changes and push your updated code to your GitHub repository.

```bash
git add .
git commit -m "Integrate Redux functionality"
git push
```

---

# Task 5: Import Details to `store.js`

## 1. Import Necessary Functions and Files

Import the required functions and files into `store.js`.

* The `configureStore()` function from the `@reduxjs/toolkit` package is used to set up the Redux store.
* The `cartReducer` from the `CartSlice.jsx` file manages the state related to the shopping cart.

```js
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './CartSlice';
```

## 2. Configure the Redux Store

Use the `configureStore()` function to set up the Redux store.

Inside the configuration object passed to `configureStore()`, the `reducer` key specifies the reducer functions.

In this case, `cartReducer` is assigned to manage the `cart` slice of the Redux state.

```js
// Create a Redux store using configureStore from Redux Toolkit
const store = configureStore({
  // Define the root reducer object
  reducer: {
    // 'cart' is the name of the slice in the store
    // and it is managed by cartReducer
    cart: cartReducer,
  },
});

export default store;
```

## 3. Export the Store

Export the configured Redux store using:

```js
export default store;
```

The store can then be used throughout the application to manage global state, for example:

```jsx
<Provider store={store}>
  <App />
</Provider>
```

## Note

* The `store.js` file is **pre-configured** in the repository and ready for use.
* Make sure you save your changes and push your code to your GitHub repository.

```bash
git add .
git commit -m "Configure Redux store"
git push
```

---

# Task 6: Set Up the Global Store

## 1. Open `main.jsx`

Navigate to the `main.jsx` file in the `src` folder.

## 2. Import the Redux Provider

The `Provider` component from the `react-redux` library is already imported.

The `Provider` component enables all components in the application to access the Redux store.

```jsx
import { Provider } from 'react-redux';
```

## 3. Import the Redux Store

Import the Redux store from the `store.js` file.

This store holds the application's state and uses the reducer defined in `CartSlice.jsx`.

```jsx
import store from './store.js';
```

## 4. Wrap the App with the Provider

Wrap the `App` component with the `Provider` component and pass the Redux store as a prop.

This allows all components in the application to access and interact with the global state managed by Redux.

```jsx
<Provider store={store}>
  <App />
</Provider>
```

---

# Deploying Your Application with GitHub Pages

## 5. Install `gh-pages`

To deploy your React application to GitHub Pages, install the `gh-pages` package.

Run the following command in the terminal:

```bash
npm install gh-pages --save-dev
```

## 6. Update `package.json`

Add the following scripts before the `"build": "vite build"` entry in your `package.json` file:

```json
"predeploy": "npm run build",
"deploy": "gh-pages -d dist",
```

Your scripts section should contain entries similar to:

```json
{
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist",
    "build": "vite build"
  }
}
```

## 7. Configure Vite

Open the `vite.config.js` file.

Add the following `base` property before the `plugins: [react()]` configuration:

```js
base: "/YOUR_REPOSITORY_NAME",
```

Replace `YOUR_REPOSITORY_NAME` with the name of your GitHub repository.

For example, if your GitHub repository is named `learning_react`:

```js
base: "/learning_react",
```

> **Note:** The repository name is case-sensitive, so make sure it matches your GitHub repository name exactly.

## 8. Deploy the Application

Run the following command in the terminal:

```bash
npm run deploy
```

This executes the `deploy` script defined in `package.json` and deploys the project to GitHub Pages using the `gh-pages` tool.

> **Note:** Whenever you make changes to your code, save all your files before running Git commands.

## 9. Push Your Changes to GitHub

Run the following commands to update your GitHub repository:

```bash
git add .
git commit -m "Deploy application to GitHub Pages"
git push
```

## 10. Open Repository Settings

Go to your GitHub repository.

1. Navigate to the repository you created.
2. Under your repository name, click **Settings**.

## 11. Open GitHub Pages Settings

In the left-hand navigation bar, locate the **Code and automation** section.

Click **Pages**.

## 12. Select the `gh-pages` Branch

In the GitHub Pages settings:

1. Open the dropdown menu currently showing **None**.
2. Select **`gh-pages`**.
3. Click **Save**.

## 13. Find Your Deployment Link

Refresh the GitHub Pages settings page.

You should see a link to your deployed application.

The URL will contain your GitHub repository name instead of the example repository name.

> **Note:** If the link does not appear immediately, wait **1–2 minutes** and refresh the page again.

## 14. Open Your Live Application

Click the generated link to open your live website.

---

## Notes

* The Redux code is **pre-configured** in the repository and ready for use.
* Make sure you save your changes and push them to your GitHub repository.
* After deploying to GitHub Pages, it may take some time for all content and images to appear properly. Wait a few extra minutes for the application to load completely.

---

# Project Completion

## Congratulations!

You have completed this project! Great work.

Before submitting your project, make sure you complete the following:

* If you have not already done so, **deploy your application**. You can deploy it using **GitHub Pages** or your own hosting platform.
* Make sure you have **pushed all updated files** to your GitHub repository.

## Summary

In this project, you:

* Created functional React components and composed and nested them.
* Implemented React Hooks, specifically `useState` and `useEffect`, to manage component-level state.
* Integrated Redux into your React application and applied Redux concepts such as:

  * Actions
  * Reducers
  * Store
* Dynamically rendered data from an array of objects in the UI.
* Used array methods such as `map()` to generate lists of components.
* Handled user events such as button selections.
* Triggered actions to add and remove items from the shopping cart.

---

# Checklist for Submission

Follow the checklist below to verify that your project meets all requirements before submission.

Submit your work through either:

* **Option 1: AI-Graded Submission and Evaluation**
* **Option 2: Peer-Graded Submission and Evaluation**

Choose the submission path that applies to your project evaluation.

# Checklist for Option 1: AI-Graded Submission and Evaluation

After completing the final project, submit the following:

## 1. `README.md`

Submit the GitHub URL of the `README.md` file containing the project details.

* Ensure the content includes the repository name `e-plantShopping`.

## 2. `AboutUs.jsx`

Submit the GitHub URL of the `AboutUs.jsx` file.

* The file should include details about the company.

## 3. `App.css`

Submit the GitHub URL of the `App.css` file.

* The file should include the background image for the **Paradise Nursery** landing page.

## 4. `App.jsx`

Submit the GitHub URL of the `App.jsx` file.

The file should include the **Paradise Nursery** landing page with:

* The company's welcome message.
* A **Get Started** button.

## 5. `CartSlice.jsx`

Submit the GitHub URL of the `CartSlice.jsx` file.

The file should include the Redux slice for the shopping cart.

Ensure it defines Redux functionality to:

* Add cart items.
* Remove cart items.
* Update cart items.

## 6. `ProductList.jsx`

Submit the GitHub URL of the `ProductList.jsx` file.

The product listing page must include the following functionality:

### Plants

* Display **at least six unique houseplants per category**.
* Each plant should include:

  * Thumbnail
  * Name
  * Price
* Group the plants into **at least three categories**.

### Add to Cart

Include an **Add to Cart** button for each plant that:

* Adds the product to the cart.
* Disables the button after the item has been added.
* Updates the cart.

### Navigation Bar

Include a navbar visible on both the **Product Listing** and **Cart** pages.

The navbar should include links to:

* **Home**
* **Plants**
* **Cart**

### Cart Icon

Display a cart icon showing the **total number of items dynamically**.

## 7. `CartItem.jsx`

Submit the GitHub URL of the `CartItem.jsx` file.

The Shopping Cart page must include:

* The **total cart amount** for all plants.
* The **total cost per plant** in the cart.
* For each cart item:

  * Thumbnail
  * Plant name
  * Unit price
* Buttons to **increase or decrease quantity** and update totals correctly.
* A **Delete** button to remove items from the cart.
* A **Checkout** button that displays **"Coming Soon"** or a similar message.
* A **Continue Shopping** button that links back to the **Product Listing** page.

## Before You Submit

* Ensure all files are **updated, committed, and pushed** to the `e-plantShopping` repository.
* Each submitted link must be a **public GitHub URL** pointing directly to the specific file.
* Verify that all functionalities work correctly before submitting.

---

# Checklist for Option 2: Peer Review Evaluation

After completing the final project, you should submit:

## 1. Deployed Application URL

Submit the URL of your deployed application, hosted on **GitHub Pages** or another hosting platform.

Ensure your application is:

* Fully functional.
* Publicly accessible.

## 2. GitHub Repository URL

Submit the GitHub URL of your public repository named:

`e-plantShopping`

Ensure all files are committed and pushed before submission.

# Project Evaluation Rubric for Peer Review

## GitHub Repository

The repository should contain:

* A public GitHub repository URL.
* Correctly implemented Redux-related files and functionality.

## Landing Page

The deployed application should include:

* A properly displayed background image.
* A paragraph describing the company.
* The company name.
* A **Get Started** button that links to the product listing page.

## Product Listing Page

The product listing page should:

* Display at least **six unique houseplants for sale**.
* Show a thumbnail, name, and price for each plant.
* Group plants into at least **three categories**.
* Include an **Add to Cart** button for each plant.

The **Add to Cart** button should:

* Add the selected plant to the shopping cart.
* Increment the shopping cart icon count.
* Become disabled after the plant is added.

## Header

The header should:

* Display on both the product listing and shopping cart pages.
* Include a shopping cart icon.
* Dynamically display the total number of items in the cart.
* Allow navigation between the product listing and shopping cart pages.

## Shopping Cart Page

The shopping cart page should:

* Display the total number of plants in the cart.
* Display the total cost of all items.
* Display the following information for each plant type:

  * Thumbnail
  * Plant name
  * Unit price
* Include buttons to increase or decrease the quantity of each plant.
* Update totals when quantities change.
* Include a **Delete** button to remove items from the cart.
* Include a **Checkout** button displaying **"Coming Soon"** or a similar message.
* Include a **Continue Shopping** button linking back to the product listing page.

# Before You Submit

* Confirm that your deployed application link opens correctly.
* Ensure your GitHub repository is **public**.
* Ensure the repository includes all the **latest updates**.
