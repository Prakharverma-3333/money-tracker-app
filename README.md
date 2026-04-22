# Money Tracker App

A simple and intuitive web application to track your income and expenses. Manage your finances by categorizing transactions, recording amounts, and monitoring your total balance in real-time.

## Features

- 📝 **Add Transactions**: Easily add income and expense transactions
- 🏷️ **Categorize Transactions**: Organize transactions by categories
- 💰 **Real-time Balance**: View your total balance that updates instantly
- 📅 **Date Tracking**: Record the date for each transaction
- 🗑️ **Delete Transactions**: Remove any transaction from your list
- 📊 **Transaction Table**: View all transactions in an organized table format
- ✅ **Input Validation**: Built-in validation for all input fields

## Tech Stack

**Backend:**
- Node.js
- Express.js (v5.2.1)
- MongoDB (Mongoose v9.4.1)
- Body Parser (v2.2.2)

**Frontend:**
- HTML5
- CSS3
- Vanilla JavaScript

**Development Tools:**
- Nodemon (v3.1.14) - Auto-restart server during development

## Project Structure

```
MoneyTrackerApp/
├── index.js                 # Express server and MongoDB setup
├── package.json            # Project dependencies and scripts
├── public/
│   ├── index.html         # Frontend HTML interface
│   ├── script.js          # Frontend JavaScript logic
│   └── style.css          # Frontend styling
└── README.md              # This file
```

## Prerequisites

Before running this application, ensure you have installed:
- Node.js (v14 or higher)
- MongoDB (running locally on port 27017)
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/money-tracker-app.git
cd money-tracker-app
```

2. Install dependencies:
```bash
npm install
```

3. Ensure MongoDB is running on your local machine:
```bash
mongod
```

4. Start the application:
```bash
npm start
```

The server will run on `http://localhost:5000`

## Usage

1. Open your browser and navigate to `http://localhost:5000`
2. Select a category (Income or Expense)
3. Enter the amount of the transaction
4. Add description/info about the transaction
5. Select the date of the transaction
6. Click "Add" button to save the transaction
7. View all transactions in the table below
8. Use the "Delete" button to remove any transaction
9. The total balance updates automatically

### Transaction Categories
- **Income**: Money coming in (will increase your balance)
- **Expense**: Money going out (will decrease your balance)

## Database Schema

The app stores transactions in MongoDB with the following structure:

```json
{
  "Category": "Income/Expense",
  "Amount": 1000,
  "Info": "Transaction description",
  "Date": "2026-04-22"
}
```

## API Endpoints

### POST /add
Adds a new transaction to the database

**Request Body:**
```json
{
  "category_select": "Income",
  "amount_input": 1000,
  "info": "Salary",
  "data_input": "2026-04-22"
}
```

### GET /
Redirects to the main HTML interface

## Future Enhancements

- User authentication and login system
- Cloud database support (MongoDB Atlas)
- Data export functionality (CSV/PDF)
- Charts and analytics dashboard
- Mobile-responsive design improvements
- Search and filter transactions
- Recurring transactions
- Budget limits and alerts

## Known Issues

- MongoDB connection string is hardcoded (should use environment variables)
- Input field naming inconsistency in backend (`category_selectamount_input`)
- No error handling for missing database records

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for any bugs or suggestions.

## License

ISC

## Author

Your Name

---

**Repository Name Suggestion:** `money-tracker-app`

This follows GitHub naming conventions (lowercase, hyphens for spacing).
