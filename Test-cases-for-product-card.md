Test cases for product card can be found [here](https://docs.google.com/spreadsheets/d/1VtTXsg2i9eodTU_afqghb1_MiUa7B5mJHTOCI8IjWb0/edit?usp=sharing) 

If the link does not open, see attached file.
[Telia-testcases-product-cards-main.xlsx](https://github.com/user-attachments/files/16589589/Telia-testcases-product-cards-main.xlsx)


| Test case ID | Test scenario                                | Test case                                            | Pre-condition                             | Test steps                                                                                                                | Test environment                                                                                                                           | Test data                                                                                                                                                                                                                                                                                                                                         | Expected result                                                               | Actual result | Status (pass/fail) |
| ------------ | -------------------------------------------- | ---------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------- | ------------------ |
| Test_case_01 | Verify the product card - brand              | Verify that the label "brand" is aligned properly    | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for   display: grid;                                 | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple, OnePlus, Samsung, Sony, Xiaomi                                                                                                                                                                                                                                                                                                             | The brand is aligned with product name, photo                                 |               |                    |
| Test_case_02 |                                              | Verify that the brand font is readable               | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for font                                             | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple, OnePlus, Samsung, Sony, Xiaomi                                                                                                                                                                                                                                                                                                             | Font is readable                                                              |               |                    |
| Test_case_03 |                                              | Verify that the brand font color is grey             | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for color                                            | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple, OnePlus, Samsung, Sony, Xiaomi                                                                                                                                                                                                                                                                                                             | Font is grey                                                                  |               |                    |
| Test_case_04 |                                              | Verify that the brand spelling is correct            | Go to e-shop home page, find product card | Check if the spelling of the word is correct                                                                              | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple, OnePlus, Samsung, Sony, Xiaomi                                                                                                                                                                                                                                                                                                             | Spelling is correct                                                           |               |                    |
| Test_case_05 | Verify the product card - title              | Verify that the label "title" is aligned properly    | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for   display: grid;                                 | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple iPhone 15, OnePlus Nord 3, Samsung Galaxy S23 FE, Sony Xperia 10 V, Xiaomi Redmi Note 13                                                                                                                                                                                                                                                    | Product name is aligned                                                       |               |                    |
| Test_case_06 |                                              | Verify that the title font is readable               | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for font                                             | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple iPhone 15, OnePlus Nord 3, Samsung Galaxy S23 FE, Sony Xperia 10 V, Xiaomi Redmi Note 14                                                                                                                                                                                                                                                    | Font is                                                                       |               |                    |
| Test_case_07 |                                              | Verify that the title font color is black            | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for color                                            | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple iPhone 15, OnePlus Nord 3, Samsung Galaxy S23 FE, Sony Xperia 10 V, Xiaomi Redmi Note 15                                                                                                                                                                                                                                                    | Font color is black                                                           |               |                    |
| Test_case_08 |                                              | Verify that the title spelling is correct            | Go to e-shop home page, find product card | Check if the spelling of the word is correct                                                                              | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple iPhone 15, OnePlus Nord 3, Samsung Galaxy S23 FE, Sony Xperia 10 V, Xiaomi Redmi Note 16                                                                                                                                                                                                                                                    | Spelling is correct                                                           |               |                    |
| Test_case_09 | Verify the product card - picture            | Verify that the picture is aligned properly          | Go to e-shop home page, find product card | Check if the photo is aligned inside of the product card and does not overlap with text                                   | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | Picture is aligned left                                                       |               |                    |
| Test_case_10 |                                              | Verify that the photo quality is good                | Go to e-shop home page, find product card | Check if the photo is visible                                                                                             | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | Picture is visible                                                            |               |                    |
| Test_case_11 | Verify the product card - color              | Verify that there are multiple options               | Go to e-shop home page, find product card | Check if there are 4 color options                                                                                        | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | Apple iPhone 15 blue, Apple iPhone 15 green, Apple iPhone 15 pink, Apple iPhone 15 yellow, OnePlus Nord gray, OnePlus Nord green, Samsung Galaxy S23 FE grey, Samsung Galaxy S23 FE lavender, Samsung S23 FE white, Sony Xperia 10 V black, Sony Xperia 10 V green, Sony Xperia 10 V white, Xiaomi Redmi Note 13 blue, Xiaomi Redmi Note 13 white | There are multiple (2 or more) options for colors                             |               |                    |
| Test_case_12 |                                              | Verify that the options are selectable               | Go to e-shop home page, find product card | Check the options are radio selections                                                                                    | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | The options can be chosen                                                     |               |                    |
| Test_case_13 | Verify the product card - price              | Verify that the price is an integer/float            | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click price and currency. 3. Check if the format is integer or float                   | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | Price is an integer                                                           |               |                    |
| Test_case_14 |                                              | Verify that the price is in euro per month           | Go to e-shop home page, find product card | Check if the price is written in euros per month                                                                          | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | 30 eu/month, 23 eu/month, 8 eu/month                                                                                                                                                                                                                                                                                                              | Price is in euros per month (eu/month)                                        |               |                    |
| Test_case_15 | Verify the product card - short description  | Verify that the short description is aligned         | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Right mouse click brand text. 3. Check styles for   display: grid;                                 | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | Description is aligned                                                        |               |                    |
| Test_case_16 | Verify the product card - stock availability | Verify that the stock availability has two options   | Go to e-shop home page, find product card | 1\. Check product cards which have stock. 2. Check product cards which do not have stock.                                 | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> | "In stock" green; "Not in stock" red, "Low stock" yellow                                                                                                                                                                                                                                                                                          | There are two options for stock "out of stock", "in stock"                    |               |                    |
| Test_case_17 | Verify the product card - order button       | Verify that the order button is clickable            | Go to e-shop home page, find product card | 1\. Open dev tools. 2. Navigate to "Source" tab. 3. Open "event listerner breakpoints". 4. Find mouse->click and mark it. | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | The order button is responsive, has a redirect link to the lead form ?        |               |                    |
| Test_case_18 |                                              | Verify that there is validation for the order button | Go to e-shop home page, find product card | Click "order" button                                                                                                      | 1\. Google Chrome Version 127.0.6533.100 desktop. 2. Mozilla Firefox version 129.0 desktop. 3. Opera One version 112.0.5197.53 desktop<br> |                                                                                                                                                                                                                                                                                                                                                   | The order button validates that 1 qty of a product is added to the order cart |               |                    |



























































































