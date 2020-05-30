# Use Case Diagram
  It contains 5 Actors.
   ### 1. New User
       New User needs to register first to do shopping.
   ### 2. Returning User
       Returning user can access the cart and start shopping after logging in. 
   ### 3. Authenticator (Admin)
       Admin can go client registration and view inventory.
   ### 4. Payment Provider.
       This actor is responsible for the payment aspect of the application.

# Sequence Diagram
  1. Customer can add, remove and can watch the contents in his cart.
  2. Once the customer wants to order, the application must verify with the database whether the quantity is available for 
     the customer to buy. Once the database sends the confirmation, the application asks for the payment methods to the 
     customer.
  3. Once the customer provides the payment information, the application must make the payment with the help of the 
     payment provider.
  4. After the payment is confirmed, the customer must be provided with the order status and the application must update
     the database.

   