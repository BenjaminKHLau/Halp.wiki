```
store = {
  user: {
     email,
     id,
     username   
  },
  businesses: {
     business: {
        address,
        business_image_url,
        category,
        city,
        contact,
        description,
        id,
        name,
        owner_id,
        state
     }
  },
  reviews: {
     review: {
        Business: {
           address,
           businessImageUrl,
           category,
           city,
           contact,
           description,
           id,
           name,
           ownerId,
           state
        },
        User: {
           email,
           username
        },
        businessId,
        id,
        imageUrl,
        review,
        stars,
        userId
     }
  },
  categories: ["category 1", "category 2", "category 3", "etc"]
}
```