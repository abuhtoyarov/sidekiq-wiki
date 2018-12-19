1. Load up the order and suborder:

```ruby
order = Core::Order.find EDITING_ORDER_ID
suborder = order.suborder
```

2. Find the product in GBMC
3. Open an example order from the Orders tab
4. Find the cart item ID in the cart item edit URL
5. Dupe it, and set the order and suborder:

```ruby
cart_item = CartItem.find( EXAMPLE_CART_ITEM_ID ).dup
cart_item.update! order: order, suborder: suborder
```

6. Find the line item ID by `pp`-ing the example suborder:

```ruby
pp Core::Suborder.find( EXAMPLE_SUBORDER_ID ).line_items;''
```

7. Dupe it, and set/unset a bunch of associations:

```ruby
line_item = Core::LineItem.find( EXAMPLE_LINE_ITEM_ID ).dup
line_item.update!(
  order: order, 
  suborder: suborder, 
  derived_value_store_id: nil, 
  cart_item: cart_item
)
```

8. Verify in MDash
