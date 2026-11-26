# 🐛 Defect & Bug Reports — SauceDemo QA Audit

---

## BUG-01: Identical Wrong Thumbnail Image Displayed Across All Inventory Products (`problem_user`)

* **Module:** Product Catalog / Inventory Page (`/inventory.html`)
* **Severity:** High
* **Priority:** P1
* **Status:** Open
* **Environment:** Desktop Browser, `https://www.saucedemo.com/inventory.html`, Account: `problem_user`

### Steps to Reproduce
1. Navigate to `https://www.saucedemo.com/`.
2. Log in using username `problem_user` and password `secret_sauce`.
3. Observe the product thumbnails rendered on the inventory grid.

### Expected Result
Each product card (Backpack, Bike Light, Bolt T-Shirt, Fleece Jacket, Onesie, Red T-Shirt) should display its own accurate, distinct product photograph.

### Actual Result
All six product cards render the same incorrect image (`Sl` / dog image) instead of their respective item images. Screenshot captured in `./screenshots/bug-01-broken-images.png`.

---

## BUG-02: Last Name Field Fails to Retain Input During Checkout Step One (`problem_user`)

* **Module:** Checkout — Information Step (`/checkout-step-one.html`)
* **Severity:** High
* **Priority:** P1
* **Status:** Open
* **Environment:** Desktop Browser, `https://www.saucedemo.com/checkout-step-one.html`, Account: `problem_user`

### Steps to Reproduce
1. Log in as `problem_user` and add any product to the shopping cart.
2. Open the cart and click **Checkout**.
3. Enter `Samitha` in **First Name**, `Wijesinghe` in **Last Name**, and `82600` in **Zip/Postal Code**.
4. Click **Continue**.

### Expected Result
The form should retain `Wijesinghe` in the **Last Name** field and navigate to `/checkout-step-two.html` (Checkout: Overview).

### Actual Result
The **Last Name** field does not accept/retain the intended input properly, blocking navigation and displaying *"Error: Last Name is required"*. Screenshot captured in `./screenshots/bug-02-checkout-lastname.png`.

---

## BUG-03: Remove Button on Inventory Page Does Not Remove Item for `problem_user`

* **Module:** Shopping Cart / Inventory Controls (`/inventory.html`)
* **Severity:** Medium
* **Priority:** P2
* **Status:** Open
* **Environment:** Desktop Browser, `https://www.saucedemo.com/inventory.html`, Account: `problem_user`

### Steps to Reproduce
1. Log in as `problem_user`.
2. Click **Add to cart** on a product so the cart badge increments.
3. Click **Remove** on the same product card.

### Expected Result
The item should be removed from the cart and the cart badge count should decrement accordingly.

### Actual Result
Clicking **Remove** fails to clear the added item state for `problem_user`. Screenshot captured in `./screenshots/bug-03-remove-item.png`.
