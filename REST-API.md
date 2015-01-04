### GET Item
```
GET /items      // get all items
GET /items/:id  // get item by id
```
### Create/Update/Delete Item
```
POST    /items      // create item
PUT     /items/:id  // update item by id
DELETE  /items/:id  // delete item by id
```
### GET Category
```
GET /categories      // get all categories
GET /categories/:id  // get categories by id
```
### Create/Update/Delete categories
```
POST    /categories      // create categories
PUT     /categories/:id  // update categories by id
DELETE  /categories/:id  // delete categories by id
```
### GET  Order
```
GET /orders                      // get all orders
GET /orders/:id                  // get order by id
GET /orders/status/:status       // get all orders with status
GET /orders/today                // get all orders for today
GET /orders/today/status/:status // get all orders for today with status
GET /orders/active/table/:alias  // get all active orders for table
```
### Create/Update/Delete Order
```
POST    /orders      // create order
PUT     /orders/:id  // update order
DELETE  /orders/:id  // delete order by id
```
### GET Table
```
GET /tables               // get all tables
GET /tables/:alias        // get table by alias
GET /tables/id/:id        // get table by id
```
### Create/Update/Delete Table
```
POST    /tables      // create table
PUT     /tables/:id  // update table
DELETE  /tables/:id  // delete table by id
```
### Get Staff
```
GET /staff                    // get all staff
GET /staff/:id                // get staff by id
GET /staff/identity/:identity // get staff by identity
GET /staff/table/:alias          // get staff by table alias
```
### Create/Update/Delete Staff
```
POST    /staff      // create staff
PUT     /staff/:id  // update staff by id
DELETE  /staff/:id  // delete staff by id
```
### Get Notifications
```
GET /notifications                    // get all notifications
GET /notifications/:id                // get notification by id
GET /notifications/table/:alias       // get all notifications for table 
```
### Create/Update/Delete notifications
```
POST    /notifications      // create notifications
PUT     /notifications/:id  // update notifications by id
DELETE  /notifications/:id  // delete notifications by id
```
