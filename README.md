# MEN Project Kickoff: Idea & Data Brainstorming

## Introduction

It's almost time to build your own full-stack application!

Before we start coding, let's spend some time thinking about what we want to build, who will use it, and what information our application needs to store.

This is a brainstorming exercise. Your answers do not need to be perfect, and you can change your mind during our project planning session.

## Project Requirements

Your application must:

- Use the MEN stack (MongoDB, Express and Node.js) with EJS.
- Start with our `men-auth-template`.
- Include a total of three schemas, including the existing User schema. One of your additional schemas may be embedded.
- Have a relationship between at least one of your additional schemas and the User schema.
- Include full CRUD functionality for at least one of your additional models.
- Perform at least one meaningful database operation involving your other schema. If it is embedded, you can save or read it through its parent model.
- Use the `isSignedIn` middleware to protect routes that require authentication.
- Have a styled, consistent visual theme.

You do not need to write any application code for this exercise.

## 1. Brainstorm Project Ideas

Think about your interests, hobbies, everyday problems, or applications that could be useful to a business or community.

Here are some ideas to get you started, along with examples of information you might store:

- **Job Application Tracker:** Applications and interviews
- **Study Planner:** Courses and study sessions
- **Restaurant Discovery:** Restaurants and reviews
- **Community Events Platform:** Events and registrations
- **Recipe Sharing Platform:** Recipes and ingredients
- **Book Club Platform:** Books and discussions
- **Maintenance Request Portal:** Maintenance requests and comments
- **Travel Planner:** Trips and destinations
- **Freelance Project Manager:** Projects and tasks
- **Fitness Tracker:** Workouts and exercises
- **Small Business Inventory System:** Products and stock movements

Remember that every idea will also include the existing User schema.

Come up with three potential project ideas:

- Idea 1: Coffee Discovery and Review Platform
- Idea 2: Home Coffee Bar Management 
- Idea 3: Book Community Platform 

## 2. Choose a Project

**What is your application about?**
A coffee discovery and review platform focused on helping coffee lovers discover unique coffee drinks and hidden gems at local cafes, Users can explore different coffee drinks, view their descriptions and locations, read reviews, save their favourites and share their own experinces  

**Who would use your application?**
Coffee enthusiasts, specialty coffee lovers and people who enjoy exploring local cafes and discovering new and interesting coffee drinks, particularly wihtin Bahrain

**What problem does your application solve, or what does it help users accomplish?**
Coffee lovers often discover intersting cafes and drinks through social media, recommendation and personal experinces, but it can be difficult to keep track of these discoveries or find useful reviews before visting a cafe, this application brings local cafes information, coffee drinks reviews and saved favourites together in one place.

**What are three things users should be able to do in your application?**

- Discover coffee drinks from local cafes.
- Share reviews, rating, photos of coffee drinks they have tried, allowing other users to explore their experiences. 
- Save coffee drink to a personal wishlist so they can easily find and try them in the future

## 3. Brainstorm Your Data

Think about what your application needs to remember, even after a user closes their browser or signs out.

For example, a maintenance request application might need to remember:

- The title of the request
- A description of the problem
- The location
- When the request was submitted
- Whether the problem has been resolved
- The user who submitted the request

Eventually, these pieces of information will become fields in our database schemas.

### Choosing Data Types

As you brainstorm, consider what type of information each field will store.

- **String:** Text, such as a title, description, address or image URL.
- **Number:** A price, quantity, rating or stock count.
- **Boolean:** Information that has two possible states, such as whether a task is completed (true or false).
- **Date:** An appointment date, deadline or submission date.
- **Array:** A list of information, such as tags, ingredients or favorite items.
- **ObjectId:** An ID that can reference another document, such as the user who created a post.
- **Embedded schema:** Information stored inside another document, such as comments inside a maintenance request.

### What about information with limited choices?

Sometimes we want a field to accept only certain values.

For example, a maintenance request might have a status of:

- Pending
- In Progress
- Resolved

Mongoose allows us to limit the accepted values of a String or Number field using something called `enum`.

You don't need to know how to write an `enum` yet. Just consider whether any of your fields should have a limited set of possible values.

### Your First Additional Schema
Cafe
**What details do you need to store?**

- name - String
- description - String
- area - String 
- image - String "image URL"
- CoffeeDrinks - Array of embedded coffee drink information
  - name - String
  - description - String
  - category - String "Hot/Iced"
  - price - Number
  - image - String "image URL"

### Your Second Additional Schema
Review
**What details do you need to store?**

- image - String "image URL"
- captions - String "personal description"
- rating - Number "1-5"
- drinkId - String "embedded coffee drink"
- cafe - ObjectId "Reference to Cafe"
- author - ObjectId "Reference to User"

## 4. Think About Your User Schema 

Our MEN Auth Template already provides a User schema that allows users to create accounts and sign in.

However, you are allowed to add additional fields to this schema to meet the needs of your application!

For example:

- A profile picture
- A display name
- A short biography
- A city
- A favorite category
- A list of saved items
- A company name

Keep the existing username and password fields, but feel free to add more!

**What additional information, if any, would you like to store about your users? (Put NONE if you don't want to change the User schema at all)**

- savedDrinks - Array of cafe id and embedded coffee drink id "for wishlist"
- role - String "User/Admin"

### User Roles (Optional)

Not every user necessarily needs to have the same permissions.

For example:

- **Customer:** Can browse products and submit orders.
- **Employee:** Can update the status of orders.
- **Admin:** Can manage products and users.

Other applications might have roles such as:

- Student and instructor
- Organizer and attendee
- Client and freelancer
- Resident and maintenance staff

You are not required to implement multiple roles. Many applications work perfectly well with just one type of user.

**Would your application benefit from different user roles?**
Yes, Admin and User

**If yes, what would those roles be, and what could each role do?**
- Admin "Me" manages cafe listing by creating, editing and deleting cafe information, managing the coffee drinks listed under each cafe, and view community reviews and delete inappropriate content.
- User can browse cafes and their coffee menus, create reviews of coffee drinks, edit and delete their own reviews, and save coffee drinks to their wishlist.
- Vistors can browse cafe listings, explore coffee menus and read reviews without registering
## 5. Think About Relationships

Think back to our Open House application.

Each listing had an `owner`, and each question had an `author`.

These relationships allowed us to identify which user a particular piece of data belonged to.

Your application must also have at least one relationship between an additional schema and the User schema.

**Which of your schemas will be related to the User schema?**
Reviews, through author field 

**Describe the relationship in a sentence.**
- review belongs to the user who created it
- A user can create many reviews
- Each review is associated with one coffee drinks offered by a cafe
- A coffee drink can have many reviews


## 6. Think About Functionality and Permissions

Your application must have full CRUD functionality for at least one of your additional models:

- **Create:** Add new data.
- **Read:** View existing data.
- **Update:** Change existing data.
- **Delete:** Remove existing data.

**Which model will have full CRUD functionality?**
Both

**What actions should require a user to be signed in?**
- Creating a review
- Editing or deleting their own reviews
- Saving or removing drinks from their wishlist
- accessing admin functionality of cafe listings CRUD


## 7. Choose a Visual Theme

Your application should have a consistent appearance.

Start thinking about how you would like your application to look and feel.

For example:

- Minimal and modern
- Elegant and sophisticated
- Bright and playful
- Warm and welcoming
- Professional and corporate
- Dark and futuristic

**Which style would suit your application?**
Cozy and playful

**What colors would you like to use?**
- Toasted Cream
- Espresso Brown
- Powder Blue

**Are there any websites or applications that inspire you?**
Coffee shops websites, creative coffee branding and pinterest 

You do not need to create a wireframe or choose exact colors yet.

## 8. Explore Stretch Goals

A stretch goal is an optional feature that you can work on after your application's essential features are complete.

One way to add interesting functionality to your application is by using an external API.

An external API allows your application to request information or functionality from another service.

For example, instead of building your own mapping software, your application could use a maps API to display locations.

Some ideas include:

- **Maps:** Display locations or nearby places.
- **Artificial Intelligence:** Add an AI assistant or recommendation feature.
- **Recipes and Nutrition:** Search recipes or retrieve food information.
- **Weather:** Display weather forecasts.
- **Books:** Retrieve book information and covers.
- **Currency Conversion:** Convert prices between currencies.
- **Image Upload:** Use a file upload or image hosting service to allow users to upload their own images.

You don't need to know how these services work yet. Keep in mind that some public APIs require an account, an API key or payment.

**Are there any additional features or APIs you would be interested in exploring?**

- Maps
- Image Upload
- Search and filtering

**How would these features benefit your application's users?**
These features would improve the discovery experince by making it easier to find cafes, explore coffee options, locate places around Bahrain and share coffee photographs

## 9. Start Thinking About User Stories

A user story describes something a user wants to accomplish.

We normally write user stories using this format:

As a [type of user], I want to [perform an action], so that [reason].

For example:

- As a resident, I want to submit a maintenance request so that I can report a problem in my apartment.
- As a resident, I want to view my previous requests so that I can check their status.
- As a maintenance employee, I want to update the status of a request so that the resident knows when the problem has been resolved.

Write three possible user stories for your application.

If you are considering multiple user roles, remember to think about each type of user.
Admin
1. As an admin, I want to create, edit, delete and view cafe listing so that I can maintain an accurate directory of local cafes.
2. As an admin, I want to manage coffee drinks listed under each cafe so that users can explore the available offerings.
3. As an admin, I want to view and delete inappropriate coffee drinks reviews so that I maintain a respectful community


User
1. As a User, I want to create a review so that I can share my experince with a particular drink.
2. As a User, I want to edit or delete my own reviews so that I can manage the content I have shared. 
3. As a User, I want to save coffee drinks to my wishlist so that I can keep track of drinks I want to try.
