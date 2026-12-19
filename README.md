# Project name:
# online-e-commerce-and-order-manegment-system

## Introduction 
the online e-commerce and order manegment sysytem is a web based application where customer can search product add item to their shopping card make payment and track their orders

## Stakeholders
customer
store admin
backend devloper
order manegment
customer support team

## uer story creation
|ID|User story|

|--|--|

|us-1|as a customer,i want to search and filter products,so that i can easily find the product.|

|us-2|as a customer ,i want to add and remove item from my shopping cart,so that i can manage my order before checkout.|

|us-3|as a customer,i want to make secure online payments,so that i can complete my purchase safely.|

|us-4|as a customeri want to track my orders,so that i can knoe the current delivery status.|

|us-5|as a store admin,i want to add ,edit,and delete product listing ,so that i can manage the product catalog.|

|us-6|as a stare admin,i want to recive low -stock alerts,so that i can restock products on time.|

|us-7|as a customer,i want to give product ratings and reviews,so that i can share my shopping experience with others.|

|us-8|as a customer,i want to request returns and refunds within 7 days of delivery,so that i can get a refund for defective product.|

## Acceptance criteria(Given_When-Then)

### us-1:searchand filter product
-**Given:** A customer is on the homepage.
-**When:** The customer enters a product name in the search box.
-**Then:** The system displays matching displays matching products.

### us-2:shoppping cart manegment
-**Given:** A customer is viewing an avaliable product.
-**When:** The customer clicks the add to cart button.
-**Then:** The product is added to the shopping cart and the cart count is updated.

### us-3:secure online payment
-**Given:** A customer has added products to the cart.
-**When:** The customer selects a paymentmethod and the payment.
-**Then:** The system confirms the order and generates an order ID

### us-4:oredr tracking
-**Given:** A customer has successfully placed an orders.
-**When:** The customer opens the my orders page.
-**Then:** The system displays the current order status and expected delivery date.

### us-5:Manage product listings
-**Given:** A store admin logged into the admin dashboard.
-**When:** The admin adds a new product with valid details.
-**Then:** the product is saved and displayed in the product catlogs.

### us-6:low stock alerts
-**Given:** A product has a minimum stack limit of 5 units.
-**When:** The product stock becomes less than 5 units.
-**Then:** The system sends a low-stock notification to the store admin.

### us-7:product rating and reviews
-**Given:** a customer has purchased and recevied a product.
-**When:** the customer submits a rating and reviews
-**Then:** the system saves and display the review.

### us-8:return and refund
-**Given:** a customer has recived a product within the last 7 days.
-**When:** the customer sub,its a valid return request.
-**Then:** the system registers the return request and displays its status.

## Defination of ready(DoR)
-description is clear.
-acceptance criteria are defined.
-story is estimeted.
-dependence are identified.
-stary is priorized.

## Defination of done
-coding is completed.
-code is reviwed.
-unit testing is complete .
-quality testing is passed.
