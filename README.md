# Playwright Automation



## 🚀 Tech Stack

* Playwright
* JavaScript
* Node.js
* Page Object Model (POM)
* Git & GitHub

---

## 📂 Project Structure

```
playwright-automation-framework
│
├── tests/                # Test case files
├── pages/                # Page Object classes
├── helpers/              # Helper utilities
├── utils/                # Common reusable utilities
├── test-data/            # Test data files (JSON)
│
├── playwright.config.js  # Playwright configuration
├── package.json          # Project dependencies
└── README.md
```


## 🧪 Test Scenarios Covered

Some of the automated scenarios include:

* User Registration
* Login and Logout
* Product Search
* Add to Cart
* Checkout Process
* File Upload
* Download Invoice
* Alerts Handling
* Product Validation

---

## ⚙️ Installation

Navigate to the project folder

```
cd playwright-automation-framework
```

Install dependencies

```
npm install
```

---

## ▶️ Running Tests

Run all tests

```
npx playwright test
```

Run tests in headed mode

```
npx playwright test --headed
```

Run the specific test file

```
npx playwright test tests/login.spec.js
```

---

## 📊 Test Reports

Playwright generates HTML reports automatically.

To open the report:

```
npx playwright show-report
```


