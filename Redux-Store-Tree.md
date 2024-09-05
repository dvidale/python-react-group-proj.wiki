<html>
<body>
<!--StartFragment--><h2 data-line="0" class="code-line" dir="auto" id="redux-store-tree" style="margin-top: 24px; font-weight: 600; margin-bottom: 16px; line-height: 1.25; font-size: 1.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgba(255, 255, 255, 0.18); border-top-color: rgba(255, 255, 255, 0.18); border-right-color: rgba(255, 255, 255, 0.18); border-left-color: rgba(255, 255, 255, 0.18); position: relative; color: rgb(191, 189, 182); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, system-ui, Ubuntu, &quot;Droid Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Redux Store Tree</h2>
Slice | Sub-Slice / State Structure | Description
-- | -- | --
location | { city: STRING, state: STRING } | Stores the user's selected city and state for filtering listings.
menuItemRating | { createMenuItemRating: { id: INT, vote: BOOLEAN }, getMenuItemRating: { menu_item_id: INT, percentage: FLOAT } } | Manages the creation and retrieval of ratings for menu items.
menuItems | { allArr: [ { id: INT, name: STRING, price: DECIMAL } ], itemArr: [ { id: INT, name: STRING, price: DECIMAL } ] } | Contains menu items available in the system and related details.
restaurants | { AllRestaurants: [ { id: INT, name: STRING, city: STRING, state: STRING, avg_rating: FLOAT } ], allCategories: [ { id: INT, name: STRING } ], selectedRestaurant: { id: INT, name: STRING } } | Stores information about restaurants, categories, and selections.
reviewsList | { allReviews: [ { id: INT, content: STRING, rating: INT } ], createReview: { content: STRING, rating: INT }, reviewSummary: { id: INT, rating: FLOAT } } | Manages review data including creation and summaries.
session | { user: { id: INT, email: STRING, first_name: STRING, last_name: STRING, username: STRING, city: STRING, state: STRING } } | Stores the logged-in user's information.
shoppingCart | { items: [ { id: INT, name: STRING, price: DECIMAL, quantity: INT } ] } | Manages items added to the shopping cart along with quantities.

<pre style="margin-top: 0px; background-color: var(--vscode-textCodeBlock-background); border: 1px solid var(--vscode-widget-border); padding: 16px; border-radius: 3px; overflow: auto; white-space: pre-wrap; color: rgb(191, 189, 182); font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code data-line="12" class="code-line language-javascript" dir="auto" style="font-family: var(--vscode-editor-font-family, &quot;SF Mono&quot;, Monaco, Menlo, Consolas, &quot;Ubuntu Mono&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Courier New&quot;, monospace); color: var(--vscode-editor-foreground); background: none; padding: 0px; border-radius: 4px; font-size: 1em; line-height: 1.357em; display: inline-block; tab-size: 4; position: relative;">  <span class="hljs-attr" style="color: rgb(156, 220, 254);">state</span>: {
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">location</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">city</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
     <span class="hljs-attr" style="color: rgb(156, 220, 254);">state</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">menuItemRating</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">createMenuItemRating</span>: {}
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">getMenuItemRating</span>: {}
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">menuItems</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">allArr</span>: []
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">itemArr</span>: []
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">restaurants</span>: {
      <span class="hljs-title class_" style="color: rgb(220, 220, 220);">AllRestaurants</span>: { ... }
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">allCategories</span>: [ ... ]
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">selectedCategory</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">"Default is null, selected is categ_name string"</span>
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">selectedRestaurant</span>: {}
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">reviewsList</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">allReviews</span>: []
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">createReview</span>: {}
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">editReview</span>: {}
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">recentReviews</span>: []
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">reviewSummary</span>: {}
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">reviewListArr</span>: []
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">singleReview</span>: {}
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">specificReviews</span>: []
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">session</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">user</span>: {
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">city</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">email</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">first_name</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">id</span>: <span class="hljs-number" style="color: rgb(184, 215, 163);">1</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">last_name</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">state</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
        <span class="hljs-attr" style="color: rgb(156, 220, 254);">username</span>: <span class="hljs-string" style="color: rgb(214, 157, 133);">""</span>
      }
    }
    <span class="hljs-attr" style="color: rgb(156, 220, 254);">shoppingCart</span>: {
      <span class="hljs-attr" style="color: rgb(156, 220, 254);">items</span>: [ ... ]
    }
  }
</code></pre><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>