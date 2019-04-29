```JS
{
  entities: {
    users: {
      11: {
        id: 11,
        email: "lorem ipsum",
        firstName: 'lorem',
        lastName: 'ipsum',
        gender: 'female',
        country: 'US'
      }
    },
    products: {
      1: {
        id: 1,
        productCode: 1000,
        shipsTo: ['US', 'Canada'],
        modelSize: 'XS',
        modelHeight: '5 ft',
        fabricStretch: 'lorem',
        fabricMaterial: 'lorem',
        mainFiberContent: 'lorem',
        careAdvice: 'lorem',
        careInstructions: 'lorem ipsum',
        price: 78.00,
        markdown: 00.00,
      }
    },
    productItems: {
      10: {
        productId: 1,
        size: XS,
        state: available
      },
      11: {
        id: 11,
        productId: 1,
        size: XS,
        state: available
      },
      12: {
        id: 12,
        productId: 25,
        size: XS,
        state: sold
      },
    },
    orders: {
      10: {
        id: 10,
        userId: 11,
        deliveryType: 'ground',
        shippingState: 'CA'
      },
    },
    orderItems: {
      10: {
        id: 10,
        orderId: 10,
        productItemId: 10,
      },
      11: {
        id: 11,
        orderId: 10,
        productItemId: 11,
      },
      12: {
        id: 12,
        orderId: 10,
        productItemId: 12,
      },
    },
    filters: {
      1: {
        id: 1,
        filterAttribute: 'top',
        filterOption: 'crop-top',
      },
      2: {
        id: 2,
        filterAttribute: 'color',
        filterOption: 'blue',
      },
    },
    productFilters: {
      10: {
        id: 10,
        filterId: 1,
        productId: 1,
      },
      11: {
        id: 11,
        filterId: 2,
        productId: 1,
      },
    },
    tags: {
      1: {
        id: 1,
        tagName: 'Athleisure',
      },
      2: {
        id: 2,
        tagName: 'Active',
      },
    },
    productTags: {
      1: {
        id: 1,
        tagId: 1,
        productId: 1,
      },
      2: {
        id: 2,
        tagId: 2
        productId: 1,
      },
    },
  },
  ui: {
    loading: true / false
    filters: [ 1, 2, 3, 4 ]
  },
  errors: {
    login: ["Incorrect username/password combination"],
    cartItems: ["Please select a size from the available options"],
  },
  session: {
    currentUserId: 2
  }
}