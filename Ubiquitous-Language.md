# Back-end

Verticale packages

## Entities
 - Manager (PK = email)
 - Customer (PK = email)
 - ShoppingCart (PK = id)
 - ShoppingCartProduct (PK = id)
 - Product (PK = name)

## Endpoints per entity(api/v1/...) -> altijd in meervoud
 - Manager en Customer geen individuele get
 - ShoppingCart (getShoppingCartById, getShoppingCartByCustomer, addProduct, removeProduct)
 - ShoppingCartProduct - geen controller
 - Product (searchProductByQuery, searchProductByName, getProductByCategory, getSales, addProduct, updateProduct(@Patch), deleteProductByName)
