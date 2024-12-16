Welcome to the API-PROJECT wiki!


Welcome to the greatest destinations yet to be explored. With this project, Our guests are welcomed to vacation and even staycation for as long as they choose to enjoy. 



Features
Spot Listings:

Users can view a list of available spots.
Each spot displays essential information like price, location, and average rating.
Users can click on a spot to view its details.
Spot Details Page:

Each spot has its dedicated details page showcasing images, description, and user reviews.
Users can leave reviews for spots they've stayed at, and owners can delete their reviews.
Users can book a spot (feature coming soon).
Spot Creation & Management:

Registered users can create new spots.
Spot owners can manage and update their spots, including adding images and descriptions.
Review System:

Users can rate and review spots they've stayed in.
Reviews are displayed with the average rating and the number of reviews.
Owners can delete reviews left on their spots.
Technologies Used
Frontend: React, Redux, React Router, CSS
Backend: Express.js, Sequelize, PostgreSQL (or SQLite in development)
Authentication: Redux for session management
UI: Custom CSS for responsive design and user-friendly experience
App.js: The main entry point of the application where routes are configured and rendered. It handles session management and rendering the appropriate page based on user interaction.

SpotsList.js: Displays a list of spots, with basic spot information and image previews. When clicked, each spot redirects to its details page.

SpotDetails.js: Displays detailed information about a specific spot, including reviews and a booking button (feature coming soon). It includes modals for adding reviews and deleting existing reviews.

CreateSpotForm.js: A form that allows users to create new spots. It includes validations for all required fields like location, description, and images.

ReviewModal.js: Modal window for submitting a review for a spot.

DeleteReviewModal.js: Modal for confirming the deletion of a review