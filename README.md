# E-commerce End-to-End Testing – SauceDemo

## Project Overview

This project demonstrates manual end-to-end testing of an e-commerce web application using SauceDemo (Swag Labs).

The goal is to validate the complete shopping workflow, from browsing products to completing an order and verifying the purchase confirmation.

**Application:** [SauceDemo](https://www.saucedemo.com/)

**Testing Type:** Manual Functional Testing  
**Testing Approach:** End-to-End (E2E) Testing  
**Test Environment:** Google Chrome – Desktop

## Testing Scope

The project covers the following modules:

- Product Listing and Product Information
- Product Sorting
- Shopping Cart Management
- Checkout Information Validation
- Checkout Overview
- Price and Tax Calculation
- Order Completion
- Purchase Confirmation and Receipt PDF

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 33 |
| Passed | 27 |
| Failed | 0 |
| Observations | 6 |
| Not Executed | 0 |

<badge color="success">End-to-End Workflow Completed Successfully</badge>

## Key Testing Activities

- Verified product names, prices, and images.
- Tested product sorting functionality.
- Tested adding and removing products from the shopping cart.
- Verified cart quantities and product information.
- Tested checkout form validation.
- Verified item total, tax, and order total calculations.
- Completed the purchase workflow.
- Verified order confirmation and purchase receipt information.

## Key Observations

Several behaviors were recorded for further investigation:

- Shopping cart icon did not display a pointer cursor on hover.
- Checkout fields accepted various input values without apparent restrictions.
- All checkout fields displayed invalid indicators when any one field was empty.
- Pressing Enter triggered Cancel instead of Continue on the checkout information page.

These observations were not classified as confirmed defects because formal application requirements were unavailable.

## Test Data and Limitations

- Application: SauceDemo
- Test Account: `standard_user`
- Coupon Code / Discount: Not available.
- Real Payment Gateway: Not verified.
- Real Shipping and Fulfillment: Not verified.

The application uses a simulated checkout workflow.

## Repository Structure

```text
ecommerce-end-to-end-testing/
│
├── README.md
│
├── Test-Documentation/
│   ├── Test-Plan.md
│   ├── Test-Cases.md
│   └── Test-Execution-Report.md
│
└── Evidence/
    └── README.md
```

## Project Documentation

- [Test Plan](Test-Documentation/Test-Plan.md)
- [Test Cases](Test-Documentation/Test-Cases.md)
- [Test Execution Report](Test-Documentation/Test-Execution-Report.md)
- [Test Evidence](Evidence/README.md)

## Skills Demonstrated

- Manual Software Testing
- End-to-End Testing
- Functional Testing
- Test Case Design and Execution
- Positive and Negative Testing
- Input Validation Testing
- Shopping Cart Testing
- Checkout Workflow Testing
- Price and Tax Calculation Verification
- Test Documentation and Reporting
- Defect Observation and Analysis

## Conclusion

This project demonstrates practical experience in testing a complete e-commerce purchasing workflow, documenting test scenarios, validating application behavior, and reporting execution results.

