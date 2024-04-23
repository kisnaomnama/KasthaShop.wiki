# User Stories

## Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- **When I'm on the /signup page:**
  - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality.
- **When I enter invalid data on the sign-up form:**
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- **When I'm on the /login page:**
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form, so that I can seamlessly access the site's functionality.
- **When I enter invalid data on the log-in form:**
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Demo User
- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
- **When I'm on either the /signup or /login pages:**
  - I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
- As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.
- **While on any page of the site:**
  - I can log out of my account and be redirected to a page displaying the landing page.

## Products
- **GET '/products' - Retrieve all the products:**
  - I can view the list of products and their details, including name, description, price, and preview image.
- **POST '/products/new' - Add new product:**
  - As an authorized user, I want to be able to add a new product to the website.
  - When I submit a form with the required product details on the '/products/new' page, the product should be added to the database.
- **DELETE '/products/:productId' - Delete a product:**
  - As an authorized user, I want to be able to delete a product from the website.
  - When I click on a delete button associated with a specific product on the '/products' page, that product should be removed from the database.
- **PUT/PATCH '/products/product/:productId' - Update a product:**
  - As an authorized user, I want to be able to update the details of a product.
  - When I submit a form with updated details for a specific product on the '/products/:productId' page, those details should be updated in the database.

## Reviews
- **GET '/products/:productId/reviews' - Retrieve all the reviews of a product:**
  - As a user, I want to be able to view all the reviews for a specific product.
  - When I visit the '/products/:productId/reviews' page, I should see a list of all reviews for that product.
- **POST '/products/:productId/reviews/new' - Add a new review to a product:**
  - As an authorized user, I want to be able to add a new review to a product.
  - When I submit a form with my review on the '/products/:productId/reviews/new' page, my review should be added to the reviews section of that product.
- **DELETE '/products/:productId/:reviewid' - Delete a review from a product:**
  - As an authorized user, I want to be able to delete my own review from a product.
  - When I click on a delete button associated with my review on the '/products/:productId/reviews' page, my review should be removed from the database.
- **PUT/PATCH '/products/:productId/:reviewId' - Update a review for a product:**
  - As an authorized user, I want to be able to update my own review for a product.
  - When I submit a form with updated content for my review on the '/products/:productId/:reviewId' page, my review should be updated in the database.

## Orders
- **GET '/orders' - Retrieve All Orders:**
   - As a buyer, I can view all my orders.
- **POST '/orders/new' - Place a New Order:**
   - As a buyer, I can place a new order by submitting a form with the required order details on the '/orders/new' page.
- **'DELETE '/orders/:orderId' - Cancel an Order:**
   - As a buyer, I can cancel an existing order by clicking on a cancel button associated with a specific order on the '/orders' page.
- **PUT/PATCH '/orders/:orderId'**
   - As a buyer, I can update the details of an existing order by submitting a form with updated details for a specific order on the '/orders/:orderId' page.

## Shopping Cart
- **GET '/cart'**: Retrieves the contents of the user's shopping cart.
- **POST '/cart/add'**: Adds a product to the user's shopping cart. Requires parameters such as productId and quantity.
- **DELETE '/cart/remove/:productId'**: Removes a specific product from the user's shopping cart. Requires the productId as a parameter.
- **PUT/PATCH '/cart/update/:productId'**: Updates the quantity of a product in the user's shopping cart. Requires the productId and new quantity as parameters.

## Wishlist
**As a** registered user 
**I want to** be able to create and manage a wishlist of products I'm interested in,
**So that I can** save items for future purchase or reference.
**Acceptance Criteria:**
- **Access Wishlist:**
   - GET '/wish-list' There should be a dedicated section or page on the website where I can access my wishlist.

- **Add Products to Wishlist:**
   - On product pages, there should be an option to add the product to my wishlist.
   - When I click on the "Add to Wishlist" button or icon, the product should be added to my wishlist.

- **View Wishlist:**
   - When I access my wishlist, I should see a list of all the products I've added, along with their details such as name, description, price, and preview image.
   - Each product in the wishlist should have options to view the product details, move it to the shopping cart, or remove it from the wishlist.

- **Manage Wishlist:**
   - I should be able to easily manage my wishlist by adding, removing, or updating products as needed.
   - There should be options to remove individual products from the wishlist or clear the entire wishlist at once.

## Checkout
- **POST '/orders/checkout'**: Initiates the checkout process, creating an order based on the contents of the user's shopping cart. Upon successful completion, it creates a new order and clears the user's shopping cart.

## Search Feature
**As a** user
**I want to** be able to search for products using a search bar,
**So that I can** easily find items I'm interested in.
**Acceptance Criteria:**
- **Search Input Field:**
   - On the homepage navigation bar, there is a displayed search input field.
- **Search Functionality:**
   - When I enter a keyword or phrase into the search input field and press Enter or click on the search icon, the website should display product details matching my search query.
   - **Route:** GET /search?query={search_query}
- **Search Results Page:**
   - GET /product/:productId- Upon performing a search, I should be redirected to a search results page displaying products matching my query.
   - Each search result should include the product name, description, price, and preview image.
- **Search Suggestions/Autocomplete:**
   - As I type my search query, the website should provide suggestions or autocomplete options based  matching product names.
- **Clear Search Option:**
   - There should be a clear option to reset the search and return to the default homepage.



