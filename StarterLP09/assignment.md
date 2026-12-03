## Step 1: Create Your Own Test Ideas
| Requirement                                         | Input or Action                   | Expected Result |
| --------------------------------------------------- | --------------------------------- | --------------- |
| A reservation must be between 1 and 31 nights.      | Input a reservation for 32 nights | Error Produced  |
| A reservation must include between 1 and 12 guests. | Input 0 guests                    | Error Produced  |
| A reservation must include between 1 and 12 guests. | Input 13 guests                   | Error Produced  |
| All requested nights must be available.             | Input impossible check-in date    | Error Produced  |
| Invalid booking information produces an error.      | Produce all correct information   | No Error Raised |

## Step 2: Use a General Prompt
| AI-Generated Idea            | Useful, Vague, Unsupported, or Incorrect | Explanation                                                                                             |
| ---------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Promo Codes & Discounts      | Unsupported                              | In terms of fees, the North Vacation Booking requirements don't have anything related to discounts      |
| Currency & Locale Conversion | Unsupported                              | Nothing related to price conversion in requirements, it's instead exclusivley USD                       |
| Last-Room Race Condition     | Vague                                    | Require simulating two users, which seems out of scope for current requirements                         |
| Payment Failures             | Useful                                   | Not in reqirements, but would be a useful feature for the booking application                           |
| Notifications & Calendar Sync| Unsupported/Vague                        | North Vacation Booking doesn't have this type of functionality, and not sure how to apply calender sync |

## Step 3: Create a Contextual Prompt
**Prompt**: 
You are a QA tester, create a set of test ideas for the North Vacation Booking app. You should generate at least 10 test ideas, and consider testing techniques that fall under black box testing. The application has the following requirements (make sure not to invent unsupported requirements): 
- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

This is the information that the test ideas should contain: 
- The requirement being tested
- The input or action
- The expected result

## Step 4: Evaluate the Contextual Response
| AI-Generated Idea                        | Accept, Revise, or Reject | Reason                                                      | Required Correction            |
| ---------------------------------------- | ------------------------- |------------------------------------------------------------ | ------------------------------ |
|  Reservation length (miniumn BVA)        |  Accept                   | Inputs follow requirements, test can be preformed.          | N/A                            |
|  Reservation nights below minimum        |  Accept                   | Boundary values are plausable for testing.                  | N/A                            |
|  Reservation length (maximum BVA)        |  Accept                   | Expected results/inputs are specific                        | N/A                            |
|  Check-in date before checkout date (EP) |  Revise                   | Testing technique doesn't really fit this context.          | Revise test to Decision Tables |
|  Guest counts below minimum              |  Accept                   | Boundary values are plausable for testing.                  | N/A                            |
|  Extra guest charge threshold (5 guest)  |  Accept                   | Nice test for verifying additional guest fee requirements.  | N/A                            |
|  Extra guest charge threshold (6 guest)  |  Accept                   | Nice test for verifying additional guest fee requirements.  | N/A                            |
|  Guest counts (maximum BVA)              |  Accept                   | Boundary values are plausable for testing.                  | N/A                            |
|  Guest counts above BVA (13+ guests)     |  Accept                   | The expected results are specific (error raised).           | N/A                            |
|  Checkout date exclusion                 |  Accept                   | Boundary values are plausable for testing.                  | N/A                            |

## Step 5: Compare the Prompts
- *Which prompt produced more useful test ideas*: Contextual Response 
- *How adding requirements changed the response*: LLM gained context, produced results that fit the vision of the assignment compared to the general prompt 
- *One weakness found in the general response*: Many of the AI generated ideas in the general response was unsupported with our current requirements/resources.  
- *One weakness that remained in the contextual response*: Most of the tests were pretty much what I would come up with when I first looked at the requirements, so there ends up being a lot of redundant bloat from my perspective. There were some ideas that I didn't think of though.
- *One test idea the LLM suggested that you had not considered*: Checkout date exclusion, specifically because the action considers booked dates from other guests. 
- *One test idea you created that the LLM missed*: Specifically testing for impossible check-in dates (dates that already passed prior to booking). 

## Step 6: Create the Final Test Cases
| Test Case ID | Requirement                                        | Preconditions   | Inputs or Actions                     | Expected Result | Source                   |
| ------------ | -------------------------------------------------- | --------------- | ------------------------------------- | --------------- | ------------------------ |
| TC-01        | All requested nights must be available.            | On "Add Booking"| Input impossible check-in date        |Error Raised     | Human-generated          |
| TC-02        | All requested nights must be available.            | On "Add Booking"| Select check-out date before check-in |Error Raised     | AI-generated and revised |
| TC-03        | A reservation must be between 1 and 31 nights.     | On "Add Booking"| Select same check-in/check-out date   |Error Raised     | AI-generated and verified|
| TC-04        | A reservation must include between 1 and 12 guests.| On "Add Booking"| Select valid booking dates, 13 guests |Error Raised     | AI-generated and verified|
| TC-05        | A reservation must include between 1 and 12 guests.| On "Add Booking"| Select valid booking dates, 12 guests |Booking succeeds | AI-generated and verified|

## Step 7: Reflect on Human and AI Responsibilities
1. What did the LLM help you complete more quickly?
    1a. Coming up with more black box test ideas outside of EP and BVA  
2. What information did the LLM misunderstand, overlook, or invent?
    2a. Without context, the general prompt LLM missunderstood the scope of the North Vacation Booking tests, suggesting things like discounts, currency and time conversions, and other concepts that aren't outlined in the requirements. 
3. What knowledge did you need to evaluate its response?
    3a. Mainly knowledge from the testing requirements and how it would apply to static testing techniques. 
4. What could happen if a tester used the response without reviewing it?
    4a. The risk of not reviewing LLM responses when generating test ideas mainly involves the LLM itself hallucinating and creating ideas that are not ideal/appropriate for actual testing. On top of that, having weak test documentation could make LLM responses even less useful.   
5. Which testing decisions should remain the responsibility of the tester?
    5a. Risk, business context, quality standards, and final release judgment with the human tester, while letting AI handle repetitive execution, test generation drafts, test data creation, and pattern scanning