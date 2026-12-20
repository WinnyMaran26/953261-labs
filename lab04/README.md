# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | ZHAXIANGWENG MURAN|
| **Nickname** | WINNY |
| **Student ID** | _692115512_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /` | 200 — serves the café order page from `public` |
| `GET /api/hello` | 200 — returns a greeting in JSON |
| `GET /api/shop` | 200 — returns the shop information |
| `GET /api/menu` | 200 — returns all nine menu items |
| `GET /api/menu?category=dessert` | 200 — returns only items in that category |
| `GET /api/menu/:id` | 200 — returns one menu item; 404 if the ID does not exist |
| `POST /api/orders` | 201 — creates an order from `itemId` and `qty`; 400 if the order data is invalid |
| `GET /api/orders` | 200 — returns all saved orders |
| `DELETE /api/orders/:id` | 204 — removes an existing order; 404 if it does not exist |
| Any other `/api` request | 404 — returns a JSON error message |
## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._
This screenshot shows two orders created on the café order page.

![Two orders on the Kad Café page](screenshot.png)


## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
A 400 response means the request reached the server but the data sent by the user is invalid, such as an order with a quantity of zero. A 404 response means the requested item or API route cannot be found. Orders disappear when the server restarts because they are stored in an array in memory rather than in a database.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
  I used ChatGPT to explain Express routes, API requests, HTTP status codes, and error messages. It also helped me with code examples and drafting this README. I tested the program with the lab tests and in the browser.