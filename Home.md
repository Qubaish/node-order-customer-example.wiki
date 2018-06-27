**Question 1**

There are lot of design patterns to implement nodeJS app, I pick Module Pattern. Module refers to small units of independent, reusable code and typically help in keeping the units of code for a project both cleanly separated and organized. Some of the main benefits are code maintainability, namespacing, reusability.

*  Keeping in mind the coding test I decided to use HTTP methods & API routes, use status code correctly and and pick the right framework e.g Express.
* And I pick mongoose ORM, it provides many goodies like middleware, plugins, population, validation, hooks.  It also creates Model abstraction which makes it easier to work with, so it looks like you are working with just objects
* So that I can easily achieve my first solution to get/put/delete/post and get some complex data.
* So in my current solution I assumed that we have limited records so that I did not apply pagination but we can do that.
*  I create filter module, with the help of this we can search orders on the basis of name and address and also in future if someone wants more filter we can easily do that in that filter module rather than to change our api logic.
* We can also define api versions (/v1/api/) but right now I define simple routes to keep code short.



**Question 2**

Keeping in mind the second case, I pick same design Module pattern and keeping in mind that we can't change the existing structure.

* So that  I have to create new table "Customers" and need some way to link with orders.
* First I thought to create bridge table so that I can easily achieve orders against the customers but 
*  then I realize its one to many relation and its against mongoose rule.
* Second I though to create composite key of customer name or address so that base on that I can get all orders but then I realize if someone update customer address or name then we can’t get customer orders
* Finally  I found population in mongoose with the help of this I can refer order table in customers so that I can easily achieve orders against my customers.
* Then I assumed we have two types of customers (GUEST/REGISTERED) so I create customerType field.
* So with the help of population I can easily achieve my second solution but the problem was still there how to create customer and link with order.
* So back to my first solution I have to do something that on order creation I have to manage customers somehow.
* So I assumed If there is a registered user then I might receive customerId so base on that If customerId exist I add order to existing customer if not then I create new customer with type GUEST.
* So I found two ways of doing this either use post hooks or create static methods, right now I create static methods of addOrder and deleteOrder from customers so that we can use anywhere in our code.
* Finally I am showing simple responses but we can use serializer to show responses in a better way.
* I also create API Documentation so that you can easily get the idea of all apis. Instructions are in README.md
* I also create test cases to maintain code stability. Instructions are in README.md

	
**Question 3**
 
 Likes
	
* Single threaded so that we can run our code asynchronously which increases app speed and scalability.
* One of the beautiful thing is Streaming in Node jS to handle large files is easy in nodejs
* Active Community
* Code sharing and reuse
* Easy to learn
* EventEmiiter module to handle events register and listen is a good way to handle synchronous code.

Dislikes
 
* Compare to rails, Rails can be a better choice for fast development.
* Heavy Computation can easily be handled in Rails rather than in node JS
* Node JS api are unstable and the changes are often backward-incompatible.
 