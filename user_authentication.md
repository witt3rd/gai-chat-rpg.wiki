# User Authentication

1. **Design User Pydantic Model**: Create a User model with fields like `username`, `email`, `hashed_password`, and `is_admin`. 

2. **Password Hashing**: Implement a password hashing function using a library like Passlib or Bcrypt. Whenever you save a user's password, don't store it in plain text, but as a hash.

3. **Create Signup Route**: Implement a FastAPI route to accept POST requests with user's `username`, `email`, and `password`. The `password` will be hashed before storing in your MongoDB database. You might also want to implement checks to ensure unique `username` and `email`.

4. **Create Login Route**: Implement a POST route for login where the user submits `username` and `password`. Verify the hashed `password` against the hash stored in the database. On successful authentication, generate a secure JWT (JSON Web Token) and return this to the user.

5. **Pydantic Models for Token and TokenData**: Create Pydantic models to manage your tokens. The `Token` model should have `access_token` and `token_type` fields, while the `TokenData` holds `username` etc.

6. **Dependency for Token Verification**: Implement a dependency function to verify the JWT from a user's request. FastAPI can use this to guard routes for authenticated users only.

Together, these steps complete basic user sign-up and login from the backend side. Test these using a tool like Swagger (included in FastAPI) or Postman.

Next, move on to the frontend:

1. **Create Signup Page**: Using Streamlit, create a page allowing users to enter `username`, `email`, and `password`. On form submission, it should POST these values to the backend signup route.

2. **Create Login Page**: Implement a similar page for user login. Upon submission, POST the `username` and `password` to your Login route. Store the returned JWT locally, as it will be needed for accessing protected routes.

3. **Authenticated Requests**: Whenever sending a request to the backend that requires authentication, include the JWT in the Authorization Header.

4. **Logout Options**: Provide a logout option. This could be as simple as forgetting the local JWT.

These steps provide your initial end-to-end authentication system!  From there you can proceed to implement other features like administrative tools or multi-character management.