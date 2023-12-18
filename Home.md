# Finance Friend  
![Logo](https://github.com/adionizio14/Group222/blob/main/docs/pictures/logo.png)

# What is Finance Friend? 

Finance Friend is a finance helper that will act as guide for users when they spend.

# What is Finance Friend For?

Finance Friend is designed to do the following:
* Take in key-values such as expenses/savings.
* Calculate total expenses
* Use the values in the 50/30/20 algorithm.
* Give a **plausible** savings plan based on the user's inputs.
* Give tips on predetermined questions that **most** people struggle with.

# What Problem Does Finance Friend Solve?

# Finance Friend Full Stack Process
This product Finance Friend was developed under a full stack software development method in which we had front elements: a web server developed in HTML, CSS, JavaScript and a mobile app created under a UI tool that generates React Native code, Thunkable. The backend piece of the product is under Google Firebase. Below is a diagram of the full stack application. 

![Full Stack Diagram](https://github.com/adionizio14/Group222/blob/main/docs/pictures/Full%20Stack%20Diagram.png)


# App Features

## Sign in/ Sign up

## Savings Screen 

## Expenses Screen

## 50/30/20 Screen

## Tips Screen 

## Input and Viewed Saved Money Feature

# Backend Schema

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "properties": {
      "bills": { "type": "string", "pattern": "^\\d+$" },
      "creditCard": { "type": "string", "pattern": "^\\d+$" },
      "goal": { "type": "string", "pattern": "^\\d+$" },
      "groceries": { "type": "string", "pattern": "^\\d+$" },
      "monthly_income": { "type": "string", "pattern": "^\\d+$" },
      "other": { "type": "string", "pattern": "^\\d+$" },
      "rent": { "type": "string", "pattern": "^\\d+$" },
      "timeline": { "type": "string", "pattern": "^\\d+$" },
      "total": { "type": "string", "pattern": "^\\d+(\\.\\d{1,2})?$" }
    },
    "required": ["bills", "creditCard", "goal", "groceries", "monthly_income", "other", "rent", "timeline", "total"]
  }
}
 

# Website 


