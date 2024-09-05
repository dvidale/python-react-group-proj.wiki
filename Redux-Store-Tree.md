## Slices of state

| **Key**          | **Slice of State Structure**                                                                                                       | **Description**                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `location`       | `{ city: "", state: "" }`                                                                                                          | Stores city and state for location data.                         |
| `menuItemRating` | `{ createMenuItemRating: {}, getMenuItemRating: {} }`                                                                               | Manages the ratings for menu items.                              |
| `menuItems`      | `{ allArr: [], itemArr: [] }`                                                                                                      | Contains all menu items and specific restaurant items.           |
| `restaurants`    | `{ AllRestaurants: { ... }, allCategories: [ ], selectedCategory: null, selectedRestaurant: {} }` | Stores restaurants, categories, and selected restaurant details. |
| `reviewsList`    | `{ allReviews: [], createReview: {}, editReview: {}, recentReviews: [], reviewSummary: {}, reviewListArr: [], singleReview: {}, specificReviews: [] }` | Manages all review-related data including creation and fetching. |
| `session`        | `{ user: { city: "Demo City", email: "demo@aa.io", first_name: "Demo", id: 1, last_name: "User", state: "Demo State", username: "Demo" } }` | Stores the logged-in user's session information.                 |
| `shoppingCart`   | `{ items: [ ] }`                                                            | Manages the items added to the shopping cart.                    |

## Whole state structure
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

