# oddball-code-challenge-repo-1756140145331-sampson-full-stack

# Coding Challenge

## Problem Description
Hello Bryce! As a potential Full Stack Engineer at Wilcore, you will be contributing to the development of form-related services and features on VA.gov. In this challenge, you will create a simple form application using React for the front end and Ruby on Rails for the back end. The application will allow users to submit their information, which will be validated and stored using a RESTful API.

Your task is to build a form that captures user information (name, email, and message), validates the input, and submits the data to a Rails API. Additionally, you will implement a simple display component to show recent submissions. 

## Requirements
- Create a React front-end application that includes:
  - A form for capturing user submissions.
  - Input validation to ensure all fields are filled out correctly.
  - A way to display the most recent submissions.
- Build a Ruby on Rails API that:
  - Accepts POST requests to save user submissions.
  - Returns a list of recent submissions when a GET request is made.
- Ensure your application adheres to basic accessibility standards.
- Use Git for version control, committing your changes regularly.

## Technical Specifications
1. **Front-end:**
   - Use React to create components for the form and submission display.
   - Use `fetch` or `axios` to communicate with the back end.
   - Implement basic form validation.
   - Follow the VA Design System principles for your components.

2. **Back-end:**
   - Create a Ruby on Rails application with a simple UserSubmission model.
   - Implement RESTful routes for creating and retrieving submissions.
   - Use JSON as the response format.

3. **Starter Code:**
   - You will find the following starter files to help you get started. Each file contains some bugs that you need to identify and fix.

### Starter Files

1. **`app/controllers/user_submissions_controller.rb`**
   ```ruby
   class UserSubmissionsController < ApplicationController
     def create
       @submission = UserSubmission.new(submission_params)
       if @submission.save
         render json: @submission, status: :created
       else
         render json: @submission.errors, status: :unprocessable_entity
       end
     end
     
     def index
       @submissions = UserSubmission.all
       render json: @submissions
     end
     
     private
     
     def submission_params
       params.require(:user_submission).permit(:name, :email, :message)
     end
   end
   ```

2. **`app/models/user_submission.rb`**
   ```ruby
   class UserSubmission < ApplicationRecord
     validates :name, presence: true
     validates :email, presence: true
     validates :message, presence: true
   end
   ```

3. **`src/components/Form.js`**
   ```javascript
   import React, { useState } from 'react';
   
   const Form = ({ onSubmit }) => {
     const [name, setName] = useState('');
     const [email, setEmail] = useState('');
     const [message, setMessage] = useState('');
     
     const handleSubmit = (e) => {
       e.preventDefault();
       onSubmit({ name, email, message });
       setName('');
       setEmail('');
       setMessage('');
     };
     
     return (
       <form onSubmit={handleSubmit}>
         <input type="text" value={name} onChange={(e) => setName(e.target.value)} placeholder="Name" required />
         <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" required />
         <textarea value={message} onChange={(e) => setMessage(e.target.value)} placeholder="Message" required />
         <button type="submit">Submit</button>
       </form>
     );
   };
   
   export default Form;
   ```

4. **`src/components/SubmissionList.js`**
   ```javascript
   import React from 'react';

   const SubmissionList = ({ submissions }) => {
     return (
       <div>
         <h2>Recent Submissions</h2>
         <ul>
           {submissions.map((submission, index) => (
             <li key={index}>{submission.name}: {submission.message}</li>
           ))}
         </ul>
       </div>
     );
   };

   export default SubmissionList;
   ```

## Evaluation Criteria
- **Functionality:** Does the application meet the requirements specified? Are submissions processed and displayed correctly?
- **Code Quality:** Is the code well-structured, and does it follow best practices? Are there appropriate comments and documentation?
- **Accessibility:** Does the application adhere to basic accessibility standards?
- **Bug Fixing:** Were you able to identify and fix the bugs in the starter files?

## Submission Instructions
- Fork this repository to your GitHub account and implement your solution.
- Create a README file that explains how to run your application, including any setup instructions.
- After completing the challenge, submit the link to your repository for review.
- Ensure your code is pushed to the main branch before submission.

Good luck, Bryce! We are excited to see your solution!