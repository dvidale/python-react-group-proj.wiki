| **Key**          | **Slice of State Structure**                                                                                                       | **Description**                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `location`       | `{
 city: "", state: "" 
}`                                                                                                          | Stores city and state for location data.                         |
| `menuItemRating` | `{ createMenuItemRating: {}, getMenuItemRating: {} }`                                                                               | Manages the ratings for menu items.                              |
| `menuItems`      | `{ allArr: [], itemArr: [] }`                                                                                                      | Contains all menu items and specific restaurant items.           |
| `restaurants`    | `{ AllRestaurants: { ... }, allCategories: [{ categ_name: 'Italian', id: 1, img_url: "fake_url" }, ...], selectedCategory: null, selectedRestaurant: {} }` | Stores restaurants, categories, and selected restaurant details. |
| `reviewsList`    | `{ allReviews: [], createReview: {}, editReview: {}, recentReviews: [], reviewSummary: {}, reviewListArr: [], singleReview: {}, specificReviews: [] }` | Manages all review-related data including creation and fetching. |
| `session`        | `{ user: { city: "Demo City", email: "demo@aa.io", first_name: "Demo", id: 1, last_name: "User", state: "Demo State", username: "Demo" } }` | Stores the logged-in user's session information.                 |
| `shoppingCart`   | `{ items: [ { description: 'item1', id: 1, item_quantity: 2 }, ... ] }`                                                            | Manages the items added to the shopping cart.                    |

```javascript
  state: {
    location: {
      city: ""
     state: ""
    }
    menuItemRating: {
      createMenuItemRating: {}
      getMenuItemRating: {}
    }
    menuItems: {
      allArr: []
      itemArr: []
    }
    restaurants: {
      AllRestaurants: { ... }
      allCategories: [ ... ]
      selectedCategory: "Default is null, selected is categ_name string"
      selectedRestaurant: {}
    }
    reviewsList: {
      allReviews: []
      createReview: {}
      editReview: {}
      recentReviews: []
      reviewSummary: {}
      reviewListArr: []
      singleReview: {}
      specificReviews: []
    }
    session: {
      user: {
        city: ""
        email: ""
        first_name: ""
        id: 1
        last_name: ""
        state: ""
        username: ""
      }
    }
    shoppingCart: {
      items: [ ... ]
    }
  }

```

