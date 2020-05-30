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
# Flow Diagram
  This is almost the same as the Sequence Diagram.
# ER Diagram
  The ER Diagram consists of 5 main classes -
  ### 1. Login
      This class consists of details of a customer's login credentials.
  ### 2. Order and Order-Line
      These classes contains all the information of the orders placed by the customer.
  ### 3. Products
      This class contains details of all the details of a product such as product ID, Title, Description etc.
  ### 4. Delivery Agency
      This class contains the details of the various retailers for the products.
  ### 5. Payment Info
      This class contains all the information of a customers payment credentials.
       
   