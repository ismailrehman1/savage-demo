# Savage Demo

A 21 Savage message board. Post a message, and every message on the board can collect thumbs up and thumbs down votes. Simple on the surface, and a clean first taste of full CRUD with a real database behind it.

**Live site:** https://savage-demo-ismail.onrender.com

![21 Savage](public/21savage.jpg)

## What it does

- Post a message with your name and it lands on the board
- Give any message a thumbs up or a thumbs down, and the counts update in the database
- Delete a message and it is gone from the board and the database
- The board is rendered fresh from MongoDB on every page load, so what you see is what is actually stored

## Built with

- Node.js and Express
- MongoDB, through the native MongoDB driver
- EJS for the pages

## How to run it

1. Clone the repo and check out the `answer` branch, that is where my code lives
2. Run `npm install`
3. Run `npm run savage`
4. Open http://localhost:3000

The hardest part was the vote buttons. A thumb is not just a number painted on the page, the click has to find the right message in MongoDB, change only its count, and then show the new number when the board renders again. My code is on the `answer` branch.
