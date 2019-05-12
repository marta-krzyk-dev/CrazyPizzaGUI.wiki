# ROUTES

## USERS

|Method|Header|Query params|Payload|Desc|
|------|---------------|----------------|----------------|----------------|
|`GET`   |`token`* ||`email`\*|Return information about the user except for password in a JSON format.|
|`PUT`   |`token`* ||`email`*, at least one of: \(`firstName`, `lastName`, `password`\)\*| Change one/more of user's information. Email change not allowed.|
|`POST`  | | | `firstName` *, `lastName`\*, `email`\*, `password`\*, `streetAddress`\*`tosAgreement`\*|Create a user account.|
|`DELETE`|`token`* ||`email`* |Delete user's account.|

## TOKENS
|Method|Header|Query params|Payload|Desc|
|------|---------------|----------------|----------------|----------------|
|`GET`   ||`id`\*||Get token's id and expiration date.|
|`PUT`   |||`id`\*, `extend`\*|With extend set to true, a valid token's lifespan is extended.|
|`POST`  ||| `email`\*, `password`\* |Log in. Return a new, valid token for the user to use with other routes.|
|`DELETE`||`id`\*||Log out.|

## MENU

|Method|Header|Query params|Payload|Desc|
|------|---------------|----------------|----------------|----------------|
|`GET` |`token`*|||Get menu as a JSON array of pizzas. |

## SHOPPINGCART
|Method|Header|Query params|Payload|Desc|
|------|---------------|----------------|----------------|----------------|
|`GET`   |`token`\*|||Get order data.|
|`PUT`   |`token`\* ||`orderId`\*, at least one of: (`pizzaId`,`amount`)*|Modify an order.|
|`POST`   |`token`\* ||pizza object, eg. `{"id":1,"amount":2}` or `{"id":1}`|Save an order to the shopping cart. `amount` field in the item is optional. If not supplied, it's set to 1.|
|`DELETE`|`token`\* |`orderid`\*||Delete an order from user's shopping cart.|

## PURCHASE
|Method|Header|Query params|Payload|Desc|
|------|---------------|----------------|----------------|----------------|
|`POST`  |`token`*, `orderId`||| Pay for the order. If the payment is successful, a receipt is emailed.|

*Required