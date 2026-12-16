# Test Cases – E-commerce End-to-End Testing

**Application:** SauceDemo  
**Test Account:** standard_user  
**Testing Type:** Manual Functional Testing

## 1. Product Listing

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-INV-001 | Verify product listing | Products are displayed | Products displayed correctly | PASS |
| TC-INV-002 | Verify product names | Product names are correct | Names displayed correctly | PASS |
| TC-INV-003 | Verify product prices | Product prices are correct | Prices displayed correctly | PASS |
| TC-INV-004 | Verify product images | Correct product images are displayed | Images displayed correctly | PASS |
| TC-INV-005 | Verify Add to Cart buttons | Buttons are available and functional | Buttons worked correctly | PASS |
| TC-INV-006 | Sort products by Name A-Z / Z-A | Products are sorted alphabetically | Sorting worked correctly | PASS |
| TC-INV-007 | Sort products by Price low-high / high-low | Products are sorted by price | Sorting worked correctly | PASS |

## 2. Shopping Cart

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-CART-001 | Add one product | Product is added to cart | Product added successfully | PASS |
| TC-CART-002 | Verify cart badge quantity | Badge displays 2 | Badge displayed 2 | PASS |
| TC-CART-003 | Add another product | Second product is added | Second product added successfully | PASS |
| TC-CART-004 | Verify multiple cart items | Both products are displayed | Both products displayed | PASS |
| TC-CART-005 | Verify cart product details | Names and prices match inventory | Details matched | PASS |
| TC-CART-006 | Remove a product | Selected product is removed | Product removed successfully | PASS |
| TC-CART-007 | Verify cart badge after removal | Badge updates correctly | Badge updated correctly | PASS |
| TC-CART-008 | Continue Shopping | User returns to inventory | Returned successfully | PASS |
| TC-CART-009 | Verify cart icon hover cursor | Pointer cursor is displayed on hover | Cursor did not change to pointer | OBSERVATION |

## 3. Checkout Information

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-CHK-001 | Verify First Name accepts various characters | Input validation follows expected rules | Various characters were accepted | OBSERVATION |
| TC-CHK-002 | Verify Last Name accepts various characters | Input validation follows expected rules | Various characters were accepted | OBSERVATION |
| TC-CHK-003 | Verify Postal Code validation | Invalid values are rejected | Arbitrary values were accepted | OBSERVATION |
| TC-CHK-004 | Submit checkout form with empty fields | User cannot continue | Validation error displayed | PASS |
| TC-CHK-005 | Verify validation indicators when a field is empty | Only invalid fields are marked invalid | All three fields displayed red X indicators | OBSERVATION |
| TC-CHK-006 | Verify Enter key behavior | Form should proceed through the appropriate action | Enter triggered Cancel and returned to previous page | OBSERVATION |

## 4. Checkout Overview

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-OV-001 | Verify checkout products | Products match cart contents | Products matched | PASS |
| TC-OV-002 | Verify product prices | Prices match inventory | Prices matched | PASS |
| TC-OV-003 | Verify Item Total | Sum of item prices is correct | $55.97 | PASS |
| TC-OV-004 | Verify Tax Calculation | Tax is calculated correctly | $4.48 (approximately 8%) | PASS |
| TC-OV-005 | Verify Order Total | Item Total + Tax is correct | $60.45 | PASS |
| TC-OV-006 | Verify Payment Information | Payment information is displayed | SauceCard #31337 displayed | PASS |
| TC-OV-007 | Verify Shipping Information | Shipping information is displayed | Free Pony Express Delivery! displayed | PASS |

## 5. Order Completion

| ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-ORDER-001 | Complete the order | Order completes successfully | Order completed successfully | PASS |
| TC-ORDER-002 | Verify order confirmation | Confirmation message is displayed | Confirmation displayed | PASS |
| TC-ORDER-003 | Verify purchase receipt PDF availability | Receipt can be saved or printed as PDF | PDF option was available | PASS |
| TC-ORDER-004 | Verify receipt data accuracy | Receipt details match the order | Receipt details matched | PASS |

## 6. Features Not Available

| Feature | Result |
|---|---|
| Coupon Code / Discount | Not Available |
| Real Payment Gateway | Not Verified |
| Real Shipping and Fulfillment | Not Verified |

## 7. Test Result Definitions

- **PASS:** Actual result matches expected result.
- **FAIL:** Actual result does not match expected result.
- **OBSERVATION:** Unexpected behavior or potential usability issue requiring further investigation.
- **NOT EXECUTED:** Test case has not been executed.
- **N/A:** Feature is not available in the tested application.
