# Test Execution Report – E-commerce End-to-End Testing

## 1. Execution Summary

**Application:** SauceDemo (Swag Labs)  
**Testing Type:** Manual Functional Testing  
**Execution Status:** Completed

| Metric | Result |
|---|---:|
| Total Test Cases | 33 |
| Passed | 27 |
| Failed | 0 |
| Observations | 6 |
| Not Executed | 0 |

## 2. Execution Results by Module

| Module | Total | Passed | Observations | Failed |
|---|---:|---:|---:|---:|
| Product Listing | 7 | 7 | 0 | 0 |
| Shopping Cart | 9 | 8 | 1 | 0 |
| Checkout Information | 6 | 1 | 5 | 0 |
| Checkout Overview | 7 | 7 | 0 | 0 |
| Order Completion | 4 | 4 | 0 | 0 |
| **Total** | **33** | **27** | **6** | **0** |

## 3. Key Observations

The following behaviors were observed during execution:

1. The shopping cart icon did not display a pointer cursor on hover, despite being clickable.
2. First Name and Last Name fields accepted various characters without apparent input restrictions.
3. Postal Code accepted arbitrary values without apparent validation restrictions.
4. When any checkout information field was empty, all three fields displayed invalid indicators.
5. Pressing Enter on the completed checkout information form triggered Cancel instead of Continue.

These observations are not classified as confirmed defects because formal application requirements were not available to establish the expected behavior.

## 4. Price Calculation Verification

The following values were verified during checkout:

| Item | Amount |
|---|---:|
| Item Total | $55.97 |
| Tax | $4.48 |
| Order Total | $60.45 |

Calculation:

- Item Total = $15.99 + $9.99 + $29.99 = $55.97
- Tax = approximately 8% of Item Total = $4.48
- Order Total = $55.97 + $4.48 = $60.45

All calculated values matched the application results.

## 5. End-to-End Workflow Verification

The complete purchase workflow was successfully tested:

1. Login to the application.
2. Browse available products.
3. Sort products.
4. Add products to the shopping cart.
5. Remove products from the shopping cart.
6. Verify cart contents and quantities.
7. Enter checkout information.
8. Verify checkout overview and price calculations.
9. Complete the order.
10. Verify order confirmation.
11. Verify purchase receipt PDF availability and data accuracy.

**Result:** The end-to-end purchase workflow completed successfully.

## 6. Testing Limitations

- Coupon Code / Discount functionality was not available.
- Real payment gateway integration was not verified.
- Real shipping and order fulfillment were not verified.
- Testing was limited to the publicly available SauceDemo application.

## 7. Conclusion

The manual testing project successfully verified the main e-commerce purchasing workflow, including product selection, cart management, checkout validation, price calculations, and order completion.

A total of 33 test cases were documented and executed. 27 passed, while 6 resulted in observations requiring further investigation.

No confirmed functional failures were identified during this test execution.

