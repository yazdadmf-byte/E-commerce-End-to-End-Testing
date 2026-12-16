# Test Plan – E-commerce End-to-End Testing

## 1. Project Overview

**Application:** SauceDemo (Swag Labs)  
**Website:** https://www.saucedemo.com/  
**Testing Type:** Manual Functional Testing  
**Testing Approach:** End-to-End (E2E) Testing

## 2. Test Objectives

The objectives of this project are to verify:

- Product listing and product information.
- Product sorting functionality.
- Shopping cart operations.
- Checkout form validation.
- Order price calculation and tax.
- Order completion and confirmation.
- Purchase receipt information and PDF availability.

## 3. Scope of Testing

### In Scope

1. Product Listing
2. Product Information
3. Product Sorting
4. Add to Cart
5. Remove from Cart
6. Cart Quantity and Product Verification
7. Checkout Information Validation
8. Item Total Calculation
9. Tax Calculation
10. Order Total Calculation
11. Order Completion
12. Purchase Confirmation
13. Purchase Receipt PDF

### Out of Scope / Not Available

- Coupon Code / Discount functionality: Not available in the tested application.
- Real Payment Gateway Integration: Not verified; the application uses simulated checkout information.
- Real Order Fulfillment and Shipping: Not verified.

## 4. Test Environment

| Item | Description |
|---|---|
| Application | SauceDemo |
| Browser | Google Chrome |
| Testing Type | Manual Testing |
| Test Account | standard_user |
| Test Data | Application-provided products |
| Platform | Desktop Web Browser |

## 5. Test Approach

Testing was performed manually using predefined test scenarios and test cases.

The testing process covered the complete shopping workflow, starting from product selection and ending with order confirmation.

Actual results were compared against expected results. Observations and potential usability issues were recorded separately from confirmed functional failures.

## 6. Entry Criteria

- Application is accessible.
- Valid test account is available.
- Product inventory page is accessible.
- Required test data is available.

## 7. Exit Criteria

- Planned test cases have been executed or their execution limitations documented.
- Actual results have been recorded.
- Observations and potential defects have been documented.
- Test execution results have been summarized.

## 8. Test Limitations

- Testing was performed against the publicly available SauceDemo application.
- Some business features, such as discounts and real payment processing, are not available in the tested application.
- Expected behavior was assessed based on observable application behavior where formal requirements were unavailable.
