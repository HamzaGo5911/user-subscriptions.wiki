Welcome to the user-subscriptions wiki!

**USER CRUD OPERATIONS**

POST http://127.0.0.1:5000/users

Normal Response codes : `204, 200`

Error Response codes : `401`
Body:

{
    "name": "junior",
    "username": "junior hamza",
    "email": "mhamza.py07@gmail.com"
}

GET http://127.0.0.1:5000/users

GET http://127.0.0.1:5000/users/ID

DELETE http://127.0.0.1:5000/users/ID

PATCH  http://127.0.0.1:5000/users/ID

**FEATURES**

POST http://127.0.0.1:5000/features

Body:

{
    "name": "Premium Coasdadntent Access",
    "description": "Offer exclusive or premium content that is only accessible to subscribers"
 
}



GET http://127.0.0.1:5000

**SUBSCRIBE**

http://127.0.0.1:5000/subscribe

Body:

{
    "user_id": "3",
    "feature_id": "1",
    "start_date": "start_date_value",
    "end_date": "end_date_value",
    "is_active": true,
    "is_feature_enabled": true
}








