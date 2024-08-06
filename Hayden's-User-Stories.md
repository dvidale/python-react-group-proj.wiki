# Hayden's User Stories

UberEats Clone, an UberEats clone, is a website for users to order delivery and rate restaurants and services.

## **1. Restaurants**
* Users should be able to view all restaurants for delivery.
* Users should be able to create a restaurant.
* Users should be able to update their restaurant(s).
* Users should be able to delete their restaurant(s).

## **2. Reviews**
* Users should be able to view all reviews on a restaurant.
* Users should be able to create a review for a restaurant.
* Users should be able to update their review for a restaurant.
* Users should be able to delete their review from a restaurant.

## **3. Shopping Cart**
### Viewing Cart
* As a logged in User I should be able to view all products added to my cart at `'/cart'`.
> * if im not logged in I should not be able to see the cart.
> > * The cart should be initially empty until something is added to the cart.
* As a User I should be able to add products to the shopping cart.
### Adding an Item to Cart / "CREATE"
> * adding an item to my cart should update the cart's total price for the item with tax and driver fee
> > * item should be added and shown in the cart.
### Removing an Item from Cart / "DELETE"
* As a User I should be able to remove products from the shopping cart.
> * removing an item should again update the cart's total price for the item with tax and driver fee 
> > * item should be removed and if there is no more items, cart should display 'nothing in cart' and total is '0'
### Purchasing Cart 
* As a User I should be able to perform a "transaction" to complete a purchase.
> * clicking "PURCHASE" should initiate a `'POST'` request 
> > * After validating a purchase, I should be redirected to the '/tracking-purchase' screen

## **4. Menu Items**
* Users should be able to view all menu items for a restaurant.
* Users should be able to add menu items to their restaurants.
* As a User I should be able to update menu items on the restaurants.
> * Clicking EDIT on an item should pop up a model form for editing that items details
> > * after SAVE CHANGES I should be redirected back to the item page with the updated item
* Users should be able to delete menu items from their restaurants.

## **5. Bonus: Search**
* Users should be able to search for restaurants.
* Users should be able to view the results of their search.

## **6. Bonus: Past Order/Reorder**
* Users should be able to view their past orders.
* Users should be able to reorder any of their past orders.