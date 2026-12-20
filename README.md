# Book Haven – Used Book Store Website

Book Haven is a simple website for a second-hand (used) book store. Visitors can browse used books by category, see the condition and price of each book, and place an order using a short order form.

This project is made using only **HTML and CSS**. No JavaScript or framework is used.

---

## Features

- Attractive home page with hero section, about section, "Why Us" and contact details
- 39 used books with title, author, category, condition and price
- Books arranged in categories: Fiction, Classic, Mystery, Educational, Marathi, Self-help and Kids
- Category buttons that jump to the selected section
- "Order Now" button on every book
- Order form with name, mobile number, book, quantity, address and payment mode
- Form validation (all fields required, mobile number must be 10 digits)
- "Order Placed!" confirmation page after the order is submitted
- Responsive design that works on mobile and desktop

---

## Technologies Used

| Technology | Use |
|-----------|-----|
| HTML5 | Structure of all pages and the order form |
| CSS3 | Design, colours, layout (Flexbox and Grid) and responsive menu |

---

## Project Structure

```
BookHaven-Simple/
│
├── index.html      -> Home page (all books, about, contact)
├── order.html      -> Book order form
├── thankyou.html   -> "Order Placed" confirmation page
├── style.css       -> Styling for all pages
└── README.md       -> Project information
```

---

## How to Run

1. Download or extract the project folder.
2. Open the folder and double-click **index.html** (it opens in any browser such as Chrome or Edge).
3. Click **Order Now** on any book, fill the form and press **Place Order**.

No installation or internet connection is needed.

---

## How the Order Works

1. The customer clicks **Order Now** on a book and reaches the order form.
2. The customer selects a book, enters details and clicks **Place Order**.
3. The browser checks that all fields are filled correctly.
4. The customer is taken to the **Order Placed!** page.

---

## How to Add a New Book

1. Open **index.html** and copy one complete `<article class="book-card"> ... </article>` block inside the right category.
2. Change the title, author, condition and price.
3. Open **order.html** and add a new `<option>` for the same book in the "Select Book" list.

---

## Limitations

- The order details are not stored in a database. The project shows the confirmation page only.
- Total amount is not calculated automatically (no JavaScript).

## Future Improvements

- Connect the order form to a database or an email service so the shop receives real orders
- Add search and automatic total calculation using JavaScript
- Add real book cover photos
- Add a shopping cart and an admin page to manage books

---

## Author

**Neha Velvankar**
B.Sc. Computer Science, ASP College, Devrukh

&copy; 2026 Book Haven. Made for learning purposes.
