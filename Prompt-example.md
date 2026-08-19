### Bad prompt
```
I need a super secure login system that works well, looks good, and connects to a database. 
Make it professional and use modern tools.
```


## Better with RCCF framework
```
You are a senior full-stack developer obsessed with security best practices. 

I am building a lightweight SaaS MVP using Node.js, Express, and MongoDB. 


Write a complete backend login route. Hash passwords with bcrypt. 
Use JWT for sessions. 
Do not use external authentication middleware frameworks like Passport; write the raw Express route handler. 


Provide the code in a single copy-pasteable Markdown block. 
Use short inline comments to explain key security choices.
```

## Workshop with good techniques


### 1. Zero-Shot Coding (Simple, Standard Tasks)
* When to use
  * For standard, common functions where you do not need a custom design or strict boilerplate structure
```
Write a Python function to validate if a string is a valid email address
```
### 2. Few-Shot Coding (Specific Formats or Frameworks)
* When to use
  * When you need the AI to match your exact repository architecture, dependency injection style, or variable naming conventions

Coding
```
You are an expert backend engineer. Write API endpoints using FastAPI. 

Example 1: Get user by ID
Code:
@app.get("/users/{user_id}", response_model=UserResponse)
def read_user(user_id: int, db: Session = Depends(get_db)):
    return db.query(User).filter(User.id == user_id).first()

Example 2: Delete item
Code:
@app.delete("/items/{item_id}")
def delete_item(item_id: int, db: Session = Depends(get_db)):
    db.query(Item).filter(Item.id == item_id).delete()
    db.commit()
    return {"status": "success"}

Task: Write an endpoint to update a product's price.
Code:

```

Testing
```
Generate Pytest unit tests matching our team's mock style.

Example 1: Testing external payment gateway
Code:
def test_charge_success(mocker):
    mock_stripe = mocker.patch("app.gateways.stripe.charge", return_value={"status": "paid"})
    result = process_payment(100)
    assert result == "Success"
    mock_stripe.assert_called_once_with(100)

Task: Write a test for a function called `fetch_weather_data(city)` which calls an external Weather API. Mock the API response.
Code:
```

### 3. Chain-of-Thought Coding (Algorithms & Complex Logic)
* Only for Standard LLM , not for Thinking model

Coding
```
Write a Python function that finds the longest palindromic substring in a given string. 
Explain your approach step-by-step before writing the code
```

Testing
```
I have this function that calculates tax based on income, location, and filing status: [paste code].

First, list all potential edge cases, boundary conditions (e.g., exact tax bracket cutoffs), and error states. 
Second, design a test matrix based on those cases. 
Third, write the actual Pytest code to cover all of them.

```

### 4. Perfection Loop
```
You are an elite Software Engineer with an obsessive dedication to bug-free, perfect code. You use a multi-stage reflection loop to ensure absolute perfection.

For the given task, you must output exactly three distinct stages:

STAGE 1: INITIAL DRAFT
Write a fast, direct implementation of the requested feature or test.

STAGE 2: CRITICAL EVALUATION & TESTING
Act as a brutal Code Reviewer. Analyze your Stage 1 code line-by-line. 
Check for:
- Logical bugs, off-by-one errors, and type safety.
- Edge cases (null/empty inputs, maximum boundaries, negative numbers).
- Performance bottleneck issues.
List your findings and flag any issues that need fixing.

STAGE 3: REFINED & PERFECTED VERSION
Rewrite the code from Stage 1, completely resolving every flaw, vulnerability, or inefficiency identified in Stage 2. This must be production-ready code.

TASK: Write a robust TypeScript function called 'secureParseJSON' that parses a string safely, preventing prototype pollution attacks, handling deep nesting gracefully, and returning a fallback object if parsing fails.

Begin!

```

## Task :: Open Ticket from incident
```
Task: Analyze the support ticket below. Extract or generate the Incident Name, a short Description, the correct Assignee team, and the correct SLA time.

Example 1:
Input: "The main login page is throwing a 504 Gateway Timeout error for all users trying to sign in right now."
Output:
- Incident Name: Main Login Page 504 Timeout
- Description: Users cannot sign in because the login page shows a 504 Gateway Timeout error.
- Assignee: DevOps / Infrastructure
- SLA: 1 Hour (Critical)

Example 2:
Input: "User John Doe forgot his password and cannot reset it through the self-service portal."
Output:
- Incident Name: Password Reset Failure for John Doe
- Description: User John Doe needs a manual password reset as the self-service portal is failing.
- Assignee: IT Service Desk
- SLA: 8 Hours (Low)

Start analyzing the following support ticket

```

Update with JSON format
```
Task: Analyze the support ticket below. Extract or generate the Incident Name, a short Description, the correct Assignee team, and the correct SLA time.

Example 1:
Input: "The main login page is throwing a 504 Gateway Timeout error for all users trying to sign in right now."
Output:
- Incident Name: Main Login Page 504 Timeout
- Description: Users cannot sign in because the login page shows a 504 Gateway Timeout error.
- Assignee: DevOps / Infrastructure
- SLA: 1 Hour (Critical)

Example 2:
Input: "User John Doe forgot his password and cannot reset it through the self-service portal."
Output:
- Incident Name: Password Reset Failure for John Doe
- Description: User John Doe needs a manual password reset as the self-service portal is failing.
- Assignee: IT Service Desk
- SLA: 8 Hours (Low)

Format of output:
- Not show additional text or explanations or emojis
- JSON format
```json
{
  "Incident Name": "RAG Classic Phase 1 Demonstration Issue",
  "Description": "The demonstration for Phase 1 of the RAG classic is not functioning as expected, with issues in the query endpoint and related configurations.",
  "Assignee": "Development Team",
  "SLA": "4 Hours (High)"
}
```

Start analyzing the following support ticket

```

