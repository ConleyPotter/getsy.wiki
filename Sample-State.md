```
// state shape
{
  "session": {
    "currentUser": {
      "email": "email@email.com",
      "fName": "David",
      "id": "a;sdlfjkas;dfl",
      "shopping-cart": {
        "1ofkan4is09af": 1,
        "1039akek23iks": 5
      },
      "imageUrl": "http://123ian3iandif.aws.com"
    }, 
    "isAuthenticated": true,
  },
  "users": {
    "a;sdlfjkas;dfl": {
      "email": "email@email.com",
      "fName": "David",
      "_id": "a;sdlfjkas;dfl",
      "productIds": [
        "1ofkan4is09af"
      ],
      "imageUrl": "http://123ian3iandif.aws.com"
    },
    "asdfie39zjas": {
      "email": "email2@email.com",
      "fName": "Lisa",
      "_id": "asdfie39zjas",
      "productIds": [
        "1039akek23iks"
      ],
      "imageUrl": "http://123ian3iandif.aws.com"
    },
    "10xlane9d": {
      "email": "email1@email.com",
      "fName": "Conley",
      "_id": "10xlane9d",
      "productIds": [],
      "imageUrl": "http://123ian3iandif.aws.com"
    }
  },
  "products": {
    "1": {
      "_id": "1ofkan4is09af",
      "Name": "A Cool Product",
      "Description": "A really cool product",
      "Price": 1.05,
      "owner_id": "10xlane9d",
      "reviews": [
        "id1", "id2"
      ],
      "imageUrl": "http://123ian3iandif.aws.com"
    },
    "2": {
      "_id": "1039akek23iks",
      "Name": "A Cool Product",
      "Description": "A really cool product",
      "Price": 1.05,
      "owner_id": "10xlane9d",
      "reviews": [
        "12kr4az4ia93", "id4"
      ],
      "imageUrl": "http://123ian3iandif.aws.com"
    }
  },
  "errors": {
    "session": [
      "error1",
      "error2"
    ],
    "products": [
      "error1",
      "error2"
    ]
  },
  "ui": {
    "modal": "signup"
  },
  "reviews": {
    "1": {
      "_id": "12kr4az4ia93",
      "Body": "I loved this product",
      "Stars": 4,
      "reviewerId": "asdfie39zjas",
      "reviewerFName": "Lisa",
      "imageUrl": "http://123ian3iandif.aws.com"
    }
  }
}
```