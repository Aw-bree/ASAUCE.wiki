```JS
{
  entities: {
    users: {
      11: {
        id: 11,
        email: "lorem ipsum",
        first_name: 'lorem',
        last_name: 'ipsum',
        gender: 'female',
        country: 'US'
      }
    },
    products: {
      1: {
        id: 1,
        product_code: 1000,
        business: "female,"
        range: 'plus',
        category: 'top',
        sub_category: 'tank-top',
        brand: 'Nike',
        title: 'lorem ipsum',
        color: 'black',
        ships_to: ['US', 'Canada'],
        model_size: 'XS',
        model_height: '5 ft',
        fabric_stretch: 'lorem',
        fabric_material: 'lorem',
        main_fiber_content: 'lorem',
        care_advice: 'lorem',
        care_instructions: 'lorem ipsum',
        price: 78.00,
        markdown: 00.00,
        search_tags: ['active', 'workout']
      }
    },
    productItems: {
      10: {
        product_id: 1,
        size: XS,
        state: available
      },
      11: {
        id: 11,
        product_id: 1,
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
        delivery_type: 'ground',
        shipping_state: 'CA'
      },
    },
    orderItems: {
      10: {
        id: 10,
        OrderId: 10,
        ProductItemId: 10,
      },
      11: {
        id: 11,
        OrderId: 10,
        ProductItemId: 11,
      },
      12: {
        id: 12,
        OrderId: 10,
        ProductItemId: 12,
      },
    },
    filters: {
      1: {
        id: 1,
        filter_attribute: 'top',
        filter_option: 'crop-top',
      },
      2: {
        id: 2,
        filter_attribute: 'color',
        filter_option: 'blue',
      },
    },
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    currentUserId: 2
  }
}