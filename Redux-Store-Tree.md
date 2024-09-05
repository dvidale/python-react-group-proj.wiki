<html>
<body>
<!--StartFragment--><h2>Redux Store Tree</h2><h3>Slices and Sub-Slices</h3>
Slice | Sub-Slice / State Structure | Description
-- | -- | --
location | { city: STRING, state: STRING } | Stores the user's selected city and state for filtering listings.
menuItemRating | { createMenuItemRating: { id: INT, vote: BOOLEAN }, getMenuItemRating: { menu_item_id: INT, percentage: FLOAT } } | Manages the creation and retrieval of ratings for menu items.
menuItems | { allArr: [ { id: INT, name: STRING, price: DECIMAL } ], itemArr: [ { id: INT, name: STRING, price: DECIMAL } ] } | Contains menu items available in the system and related details.
restaurants | { AllRestaurants: [ { id: INT, name: STRING, city: STRING, state: STRING, avg_rating: FLOAT } ], allCategories: [ { id: INT, name: STRING } ], selectedRestaurant: { id: INT, name: STRING } } | Stores information about restaurants, categories, and selected restaurants.
reviewsList | { allReviews: [ { id: INT, content: STRING, rating: INT } ], createReview: { content: STRING, rating: INT }, reviewSummary: { id: INT, rating: FLOAT } } | Manages review data, including creation and summaries.
session | { user: { id: INT, email: STRING, first_name: STRING, last_name: STRING, username: STRING, city: STRING, state: STRING } } | Stores the logged-in user's information.
shoppingCart | { items: [ { id: INT, name: STRING, price: DECIMAL, quantity: INT } ] } | Manages items added to the shopping cart, along with quantities.

<!--EndFragment-->
</body>
</html>