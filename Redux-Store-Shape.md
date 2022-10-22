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
        },
        User: {
        
        },
        businessId,
        id,
        imageUrl,
        review,
        stars,
        userId
     }
  }
}