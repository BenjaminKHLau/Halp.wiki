## Get the Current User
* Require Authentication: true
* Request
* Method: GET
* URL: “/api/profile”
* Body: None

* Response
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`
{
  "id": 1,
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@gmail.com",
  "username": "JohnSmith"
}
`

## Get the Selected Business
* Require Authentication: true
* Request
* Method: GET
* URL: “/api/businesses/:businessId”
* Body: None

* Response
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
  "id": 1,
  "ownerId": 1,
  "name": "McDonalds",
  "email": "mikkyds@gmail.com",
  "description": "dank food",
  "address": "123 food way",
  "city": "Dallas",
  "state": "Texas",
  "country": "United States",
  "hours": "{
	Sunday: “openTime” - “closeTime”,
	Monday: “openTime” - “closeTime”,
	Tuesday: “openTime” - “closeTime”,
	Wednesday: “openTime” - “closeTime”,
	Thursday: “openTime” - “closeTime”,
	Friday: “openTime” - “closeTime”,
	Saturday: “openTime” - “closeTime”
}",
  "contact": "123-456-7890",
  "categoryId": 1,
  "images": [url, …, url]
}`

## Create a Business
* Require Authentication: true
* Request
* Method: POST
* URL: “/api/businesses”
* Body: 
`{
  "ownerId": 1,
  "name": "McDonalds",
  "email": "mikkyds@gmail.com",
  "description": "dank food",
  "address": "123 food way",
  "city": "Dallas",
  "state": "Texas",
  "country": "United States",
  "hours": "{
	Sunday: “openTime” - “closeTime”,
	Monday: “openTime” - “closeTime”,
	Tuesday: “openTime” - “closeTime”,
	Wednesday: “openTime” - “closeTime”,
	Thursday: “openTime” - “closeTime”,
	Friday: “openTime” - “closeTime”,
	Saturday: “openTime” - “closeTime”
}",
  "contact": "123-456-7890",
  "categoryId": 1,
  "images": url
}
`

* Response
`{Status Code: 201}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
  "id": 1,
  "ownerId": 1,
  "name": "McDonalds",
  "email": "mikkyds@gmail.com",
  "description": "dank food",
  "address": "123 food way",
  "city": "Dallas",
  "state": "Texas",
  "country": "United States",
  "hours": "{
	Sunday: “openTime” - “closeTime”,
	Monday: “openTime” - “closeTime”,
	Tuesday: “openTime” - “closeTime”,
	Wednesday: “openTime” - “closeTime”,
	Thursday: “openTime” - “closeTime”,
	Friday: “openTime” - “closeTime”,
	Saturday: “openTime” - “closeTime”
}",
  "contact": "123-456-7890",
  "categoryId": 1,
  "images": url
}
`


## Update a Business
* Require Authentication: true
* Request
* Method: PUT
* URL: “/api/businesses/:businessId”
* Body: 
`{
  "ownerId": 1,
  "name": "McDonalds",
  "email": "mikkyds@gmail.com",
  "description": "dank food",
  "address": "123 food way",
  "city": "Dallas",
  "state": "Texas",
  "country": "United States",
  "hours": "{
	Sunday: “openTime” - “closeTime”,
	Monday: “openTime” - “closeTime”,
	Tuesday: “openTime” - “closeTime”,
	Wednesday: “openTime” - “closeTime”,
	Thursday: “openTime” - “closeTime”,
	Friday: “openTime” - “closeTime”,
	Saturday: “openTime” - “closeTime”
}",
  "contact": "123-456-7890",
  "categoryId": 1,
}
`

* Response
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
  "id": 1,
  "ownerId": 1,
  "name": "McDonalds",
  "email": "mikkyds@gmail.com",
  "description": "dank food",
  "address": "123 food way",
  "city": "Dallas",
  "state": "Texas",
  "country": "United States",
  "hours": "{
	Sunday: “openTime” - “closeTime”,
	Monday: “openTime” - “closeTime”,
	Tuesday: “openTime” - “closeTime”,
	Wednesday: “openTime” - “closeTime”,
	Thursday: “openTime” - “closeTime”,
	Friday: “openTime” - “closeTime”,
	Saturday: “openTime” - “closeTime”
}",
  "contact": "123-456-7890",
  "categoryId": 1,
}
`

## Delete a Business
* Require Authentication: true
* Request
* Method: DELETE
* URL: “/api/businesses/:businessId”
* Body: None
* Successful Response:
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`

* Body: `{message: “Successfully deleted”, statusCode: 200}`  




## Create a Review
* Require Authentication: true
* Request
* Method: POST
* URL: “/api/businesses/:businessId”
* Body: 
 `{
      "review": "This was a delicious place!",
      "stars": 5,
      "reviewImg": url,
	"businessId": :businessId,
      }`
* Response
`{Status Code: 201}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "review": "This was a delicious place!",
      "stars": 5,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
     }`

## Get the Reviews by the Business:
* Require Authentication: False
* Request
* Method: GET
* URL: “/api/businesses/:businessId/reviews”
* Body: None

* Response
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
  "Reviews": [
    {
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "review": "This was a delicious place!",
      "stars": 5,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
      },
      "Business": {
        "id": 1,
        "ownerId": 1,
        "address": "123 Disney Lane",
        "city": "San Francisco",
        "state": "California",
        "country": "United States of America",
        "name": "App Academy",
        "price": 123
      },
      "ReviewImage": [url, url, …, url],
   ]
}`


## Update a Review
* Require Authentication: true
* Request
* Method: PUT
* URL: “/api/reviews/:reviewId”
* Body: 
` {
      "review": "This was a delicious place!",
      "stars": 5,
      }`
* Response
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "review": "This was a delicious place!",
      "stars": 5,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
     }
`

## Delete a Review
* Require Authentication: true
* Request
* Method: DELETE
* URL: “/api/reviews/:reviewId”
* Body: None
* Successful Response:
`{Status Code: 200}`
* Headers:
`{Content-Type: application/json}`

* Body: 
`{message: “Successfully deleted”, statusCode: 200}`

## Create a Category
* Require Authentication: true
* Request
* Method: POST
* URL: “/api/categories”
* Body: `{
“Categories”: “name of category”
}`
* Response：
`{Status Code: 201}`
* Headers:
`{Content-Type: application/json}`
* Body: 
`{
      "id": 1,
      “Category”: “category name”,
     }`

