# API Reference

Base URL: http://localhost:5000/api

## Auth / Users
POST /users - register
POST /users/login - login (returns JWT)
GET /users/me - current user (auth)

## Products
POST /product/addProduct (auth) - create product
PUT /product/:id - update product
DELETE /product/:id - delete product
GET /product/:id - get product
POST /product/ - list products
PUT /product/wishlist (auth) - wishlist toggle
PUT /product/rating (auth) - rate product

## Orders
POST /order/placeOrder - place order
GET /order/getOrders/:id - get orders (by user/store)

## Stores
GET /stores/getStores/:id (auth) - list stores for user
POST /stores/createNew (auth) - create store
GET /stores/start/:id - start store (should be auth)
GET /stores/stop (auth) - stop store

## Setup
POST /completeSetup/completeSetup
POST /completeSetup/install/:id
POST /completeSetup/start/:id

> Harden security by adding auth to sensitive routes.
