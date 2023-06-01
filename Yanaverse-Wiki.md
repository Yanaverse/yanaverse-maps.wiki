# Architecture Overview

This architecture provides a high-level overview of the components and technologies involved in developing the Yanaverse-Map app with React-Leaflet for map interfacing and UniPass for on-chain user authentication. It covers the user abilities, app features, and the various layers involved in the development process.

## Frontend:

- Use React as the JavaScript library for building the user interface.
- Utilize React-Leaflet library to integrate the interactive map interface.
- Incorporate the UniPass React.js SDK for on-chain user authentication.
- Use HTML, CSS, and JavaScript to design and style the user interface.
- Implement components for user sign-up, sign-in, creating posts, displaying posts, and voting functionality.
- Use React Router for managing navigation between different views.
- Utilize state management libraries like Redux or React Context API to manage application state.

## Backend:

- Use Node.js as the server-side runtime environment.
- Employ Express.js as the web application framework.
- Utilize MongoDB as the database for storing user information, posts, and metadata.
- Use Mongoose as the Object-Document Mapping (ODM) library for MongoDB.
- Implement RESTful APIs for user authentication, post creation, post retrieval, voting, and geolocation verification.
- Integrate UniPass SDK on the server-side for validating on-chain user authentication.
- Implement authentication middleware to protect certain routes and APIs.

## Database:

- Use MongoDB as the NoSQL database to store user information, posts, and metadata.
- Design appropriate collections and schemas to represent users and posts.
- Ensure proper indexing for efficient query operations.
- Implement necessary CRUD operations for data manipulation.

## Deployment:

- Utilize a hosting provider like DigitalOcean to deploy the application.
- Set up a virtual private server (VPS) on DigitalOcean for hosting the backend.
- Configure the server environment with Node.js and MongoDB.
- Deploy the frontend as a static website using platforms like Netlify, Vercel, or GitHub Pages.

## Additional components:

- Implement UniPass onChain Seedless Onboarding for user sign-up and sign-in without requiring a seed phrase.
- Utilize the UniPass React.js SDK to integrate UniPass functionality in the frontend.
- Implement post creation functionality that includes date, media (image/video), and text.
- Incorporate basic Quadric voting (up and down) for posts.
- Display the map on the single-page web app, using React-Leaflet library for map interfacing.
- Implement a list of posts as a right sidebar, filtered by locations on the header.
- Display the current location of users on the map with a beeping indicator.
- Perform on-chain logging of post metadata corresponding to the UniPass address created during sign-up.
- Implement periodic geolocation verification for enhanced user experience and security.
