# Training
INDUSTRIAL TRAINING DAILY DIARY

Project: Hotel Management System

Project Domain: Web Development – Frontend
Training Duration: 30 Days
Development Level: Intermediate
Technologies Used: HTML5, CSS3, JavaScript
Development Tools: Visual Studio Code, Google Chrome, Browser Developer Tools

⸻

WEEK 1 – FUNDAMENTALS AND PROJECT PLANNING

DAY 1 – Introduction to Web Development and Project Understanding

Objective: To understand frontend web development and analyse the requirements of the Hotel Management System.

Work Performed:

1. Studied the fundamentals of web development and the role of frontend technologies.
2. Understood the difference between frontend and backend development.
3. Explored HTML, CSS and JavaScript and their individual purposes.
4. Analysed the requirements of a Hotel Management System.
5. Identified the main users of the system, including hotel customers and administrators.
6. Listed the major functionalities required in the frontend.
7. Studied examples of existing hotel websites to understand their layouts and design patterns.

Planned Project Modules:

* Home Page
* About Us Page
* Room Management Interface
* Room Details Section
* Booking Page
* Login and Registration Pages
* Contact Us Page

Learning Outcome: Developed a clear understanding of frontend development and established the initial requirements and scope of the Hotel Management System.

DAY 2 – HTML5 Structure and Semantic Elements

Objective: To understand HTML5 and create the structural foundation of the project.

Work Performed:

1. Studied the structure of an HTML5 document.
2. Practised using semantic elements such as header, nav, main, section, article and footer.
3. Understood the importance of semantic HTML in website accessibility and organisation.
4. Created the initial HTML structure for the Hotel Management System.
5. Added navigation links and different content sections.
6. Tested the HTML structure in Google Chrome.

Code Snapshot: HTML5 Basic Structure

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>Hotel Management System</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Grand Palace Hotel</h1>
    </header>
    <nav>
        <a href="index.html">Home</a>
        <a href="rooms.html">Rooms</a>
        <a href="booking.html">Booking</a>
    </nav>
    <main>
        <section>
            <h2>Welcome to Our Hotel</h2>
            <p>Experience comfort and luxury.</p>
        </section>
    </main>
    <footer>
        <p>All Rights Reserved.</p>
    </footer>
</body>
</html>

Learning Outcome: Learned to create organised webpages using HTML5 semantic elements and established the basic structure of the project.

DAY 3 – Advanced HTML Forms and Input Elements

Objective: To understand HTML forms and develop structured forms for collecting customer information.

Work Performed:

1. Studied different HTML input types.
2. Practised using text, email, password, date and number inputs.
3. Learned about required, placeholder, min and max attributes.
4. Created a customer information form.
5. Added labels and dropdown menus for better usability.
6. Used fieldset and legend to group related form information.
7. Tested form submission and browser-level validation.

Code Snapshot: Customer Booking Form

<form id="bookingForm">
    <label for="name">Full Name:</label>
    <input type="text" id="name"
           placeholder="Enter your name" required>
    <label for="email">Email:</label>
    <input type="email" id="email"
           placeholder="Enter your email" required>
    <label for="checkin">Check-in Date:</label>
    <input type="date" id="checkin" required>
    <label for="checkout">Check-out Date:</label>
    <input type="date" id="checkout" required>
    <label for="room">Room Type:</label>
    <select id="room">
        <option>Single Room</option>
        <option>Double Room</option>
        <option>Deluxe Room</option>
        <option>Suite</option>
    </select>
    <button type="submit">Book Now</button>
</form>

Learning Outcome: Gained practical knowledge of HTML forms and learned how to collect structured information from hotel customers.

DAY 4 – Introduction to CSS3 and Styling Techniques

Objective: To understand CSS3 and apply styling to the project webpages.

Work Performed:

1. Studied the CSS syntax and different types of selectors.
2. Learned the difference between class and ID selectors.
3. Practised using external stylesheets.
4. Applied background colours, font styles and text alignment.
5. Used margins, padding and borders to improve webpage appearance.
6. Created a consistent colour scheme for the hotel website.
7. Applied styling to the navigation bar and main content sections.

Code Snapshot: Basic CSS Styling

body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}
header {
    background-color: #172b4d;
    color: white;
    text-align: center;
    padding: 25px;
}
nav {
    background-color: #243b5a;
    padding: 15px;
    text-align: center;
}
nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}
nav a:hover {
    color: #f4c542;
}

Learning Outcome: Learned how to apply CSS styling and create a visually consistent interface.

DAY 5 – CSS Box Model and Layout Management

Objective: To understand the CSS Box Model and control the layout of different webpage components.

Work Performed:

1. Studied the four components of the CSS Box Model: content, padding, border and margin.
2. Practised controlling element width and height.
3. Learned about display properties such as block, inline and inline-block.
4. Used Flexbox to align different webpage elements.
5. Created separate layout sections for hotel information.
6. Adjusted spacing between images, headings and buttons.
7. Tested different layout arrangements.

Code Snapshot: CSS Box Model

.room-card {
    width: 300px;
    padding: 20px;
    margin: 15px;
    border: 1px solid #ddd;
    border-radius: 10px;
    box-sizing: border-box;
}
.room-container {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
    flex-wrap: wrap;
}

Learning Outcome: Understood how the CSS Box Model and Flexbox help in designing properly aligned webpage layouts.

DAY 6 – CSS Grid and Responsive Layout Concepts

Objective: To learn CSS Grid and create organised layouts for displaying hotel information.

Work Performed:

1. Studied the working of CSS Grid.
2. Learned about grid-template-columns and grid-template-rows.
3. Practised creating multiple columns and rows.
4. Used CSS Grid to organise room information.
5. Compared Flexbox and Grid layouts.
6. Improved the arrangement of images and content.
7. Tested the layout at different browser widths.

Code Snapshot: CSS Grid Layout

.rooms-container {
    display: grid;
    grid-template-columns:
        repeat(3, 1fr);
    gap: 25px;
    padding: 30px;
}
.room-card {
    background: white;
    border-radius: 12px;
    padding: 15px;
    box-shadow: 0 3px 10px
                rgba(0,0,0,0.1);
}
.room-card img {
    width: 100%;
    border-radius: 8px;
}

Learning Outcome: Learned to use CSS Grid for arranging multiple content sections in a clean and organised manner.

DAY 7 – Project Planning and File Organisation

Objective: To plan the project architecture and organise the development files.

Work Performed:

1. Finalised the main requirements of the Hotel Management System.
2. Planned the structure of all required webpages.
3. Created a main project directory.
4. Created separate folders for CSS, JavaScript and images.
5. Created individual HTML files for different modules.
6. Connected external CSS and JavaScript files.
7. Prepared a development plan for the upcoming project activities.

Proposed Project Structure:

Hotel-Management-System/
│
├── index.html
├── about.html
├── rooms.html
├── booking.html
├── login.html
├── register.html
├── contact.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    ├── hotel.jpg
    ├── room1.jpg
    ├── room2.jpg
    └── room3.jpg

Learning Outcome: Learned the importance of proper project planning, directory organisation and separation of HTML, CSS and JavaScript files.

⸻

WEEK 2 – WEBSITE DESIGN AND FRONTEND DEVELOPMENT

DAY 8 – Designing the Homepage

Objective: To develop the main homepage of the Hotel Management System.

Work Performed:

1. Created the homepage using HTML5.
2. Designed the header section containing the hotel name and navigation menu.
3. Added a hero section with a hotel background image.
4. Added a welcome message and introductory description.
5. Created buttons for exploring rooms and making bookings.
6. Applied CSS styling to improve the overall appearance.
7. Adjusted the alignment and spacing of homepage elements.

Code Snapshot: Homepage Hero Section

<section class="hero">
    <div class="hero-content">
        <h1>Welcome to Grand Palace</h1>
        <p>
            Experience luxury, comfort
            and exceptional hospitality.
        </p>
        <a href="rooms.html" class="btn">
            Explore Rooms
        </a>
    </div>
</section>
.hero {
    min-height: 450px;
    background:
    linear-gradient(rgba(0,0,0,.5),
                    rgba(0,0,0,.5)),
    url("../images/hotel.jpg");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    text-align: center;
}

Learning Outcome: Successfully developed the initial homepage and learned how to create attractive hero sections using HTML and CSS.

DAY 9 – Navigation Bar and Multi-Page Linking

Objective: To create a functional navigation system connecting all project webpages.

Work Performed:

1. Designed a navigation bar for the website.
2. Added links to all major project modules.
3. Used anchor tags for navigation between webpages.
4. Applied hover effects to navigation links.
5. Improved navigation spacing and alignment.
6. Tested all navigation links.
7. Corrected incorrect file paths and linking issues.

Code Snapshot: Navigation Menu

<nav class="navbar">
    <div class="logo">
        Grand Palace
    </div>
    <ul class="nav-links">
        <li><a href="index.html">Home</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="rooms.html">Rooms</a></li>
        <li><a href="booking.html">Booking</a></li>
        <li><a href="contact.html">Contact</a></li>
    </ul>
</nav>

Learning Outcome: Learned how to create a multi-page website and establish navigation between different modules.

DAY 10 – Developing the About Us Page

Objective: To create an informative About Us webpage.

Work Performed:

1. Created a separate About Us HTML file.
2. Added information about the hotel’s background and services.
3. Designed different sections for hotel facilities.
4. Added images to improve visual presentation.
5. Used CSS Flexbox to align text and images.
6. Applied headings, paragraphs and content sections.
7. Tested the page and checked its consistency with the homepage.

Code Snapshot: About Section

<section class="about">
    <div class="about-image">
        <img src="images/hotel.jpg"
             alt="Hotel Interior">
    </div>
    <div class="about-content">
        <h2>About Our Hotel</h2>
        <p>
            Our hotel provides comfortable
            accommodation and quality
            hospitality services.
        </p>
        <p>
            We focus on customer comfort,
            convenience and satisfaction.
        </p>
    </div>
</section>

Learning Outcome: Learned how to design informative webpage sections and organise content using HTML and CSS.

DAY 11 – Developing the Rooms Display Module

Objective: To create a room listing interface displaying different room categories.

Work Performed:

1. Created the Rooms webpage.
2. Identified different hotel room categories.
3. Added room images and descriptions.
4. Displayed room prices for demonstration.
5. Created individual room cards.
6. Used CSS Grid to arrange room cards.
7. Added buttons to navigate to the booking page.

Code Snapshot: Room Card

<div class="room-card">
    <img src="images/room1.jpg"
         alt="Deluxe Room">
    <h3>Deluxe Room</h3>
    <p>
        Spacious room with modern
        facilities and comfortable beds.
    </p>
    <h4>₹3000 / Night</h4>
    <a href="booking.html">
        <button>Book Now</button>
    </a>
</div>

Learning Outcome: Learned to create reusable-looking content cards and display room information in an organised format.

DAY 12 – Room Categories and Facilities

Objective: To improve the room listing interface by adding more detailed information.

Work Performed:

1. Added different room categories such as Single, Double, Deluxe and Suite.
2. Added descriptions of room facilities.
3. Included information about Wi-Fi, air conditioning and room service.
4. Improved room images and their dimensions.
5. Added price information for different categories.
6. Improved card spacing and visual hierarchy.
7. Tested the room display section.

Learning Outcome: Learned how to present detailed room information and improve the user experience through structured content.

DAY 13 – Designing the Booking Interface

Objective: To develop a user-friendly hotel reservation interface.

Work Performed:

1. Created the Booking webpage.
2. Designed a booking form using HTML5.
3. Added customer name and email fields.
4. Added check-in and check-out date selection.
5. Added room category selection.
6. Added the number of guests field.
7. Styled the form using CSS.
8. Organised form fields into logical sections.

Code Snapshot: Booking Form

<form id="bookingForm">
    <input type="text"
           id="customerName"
           placeholder="Customer Name"
           required>
    <input type="email"
           id="customerEmail"
           placeholder="Email Address"
           required>
    <label>Check-in Date</label>
    <input type="date"
           id="checkin"
           required>
    <label>Check-out Date</label>
    <input type="date"
           id="checkout"
           required>
    <select id="roomType">
        <option value="">Select Room</option>
        <option value="2500">Single Room</option>
        <option value="3000">Double Room</option>
        <option value="5000">Suite</option>
    </select>
    <button type="submit">
        Confirm Booking
    </button>
</form>

Learning Outcome: Developed a structured booking interface and understood the design of reservation forms.

DAY 14 – Introduction to JavaScript and DOM Manipulation

Objective: To understand JavaScript and use it to make the website interactive.

Work Performed:

1. Studied JavaScript variables, data types and operators.
2. Learned about functions and conditional statements.
3. Understood the Document Object Model (DOM).
4. Practised selecting HTML elements using getElementById.
5. Used event listeners to respond to user actions.
6. Connected JavaScript files with HTML webpages.
7. Created simple interactive buttons.

Code Snapshot: DOM Manipulation

document.getElementById("welcomeBtn")
.addEventListener("click", function() {
    alert("Welcome to Grand Palace Hotel!");
});

Learning Outcome: Understood how JavaScript interacts with HTML elements and makes webpages dynamic.

⸻

WEEK 3 – JAVASCRIPT FUNCTIONALITY AND INTERACTIVE FEATURES

DAY 15 – JavaScript Form Validation

Objective: To implement client-side validation in the hotel booking form.

Work Performed:

1. Studied the importance of form validation.
2. Used JavaScript to retrieve user input.
3. Checked whether required fields were empty.
4. Validated the email input.
5. Checked whether the check-in and check-out dates were valid.
6. Displayed appropriate error messages.
7. Tested the form using valid and invalid information.

Code Snapshot: Basic Form Validation

const form = document.getElementById("bookingForm");
form.addEventListener("submit", function(e) {
    e.preventDefault();
    let name = document.getElementById(
        "customerName").value.trim();
    let email = document.getElementById(
        "customerEmail").value.trim();
    if (name === "" || email === "") {
        alert("Please fill all required fields.");
        return;
    }
    alert("Booking form submitted successfully!");
});

Learning Outcome: Learned how to validate customer information using JavaScript and prevent incomplete form submission.

DAY 16 – Check-in and Check-out Date Validation

Objective: To implement date-related validation in the booking interface.

Work Performed:

1. Studied JavaScript Date objects.
2. Learned how to convert input values into date objects.
3. Compared check-in and check-out dates.
4. Prevented the selection of past check-in dates.
5. Ensured that the check-out date was later than the check-in date.
6. Tested the form using different date combinations.

Code Snapshot: Date Validation

function validateDates() {
    let checkin = new Date(
        document.getElementById("checkin").value
    );
    let checkout = new Date(
        document.getElementById("checkout").value
    );
    if (checkout <= checkin) {
        alert(
          "Check-out must be after check-in."
        );
        return false;
    }
    return true;
}

Learning Outcome: Learned to handle date inputs and apply logical validation to hotel reservation forms.

DAY 17 – Room Selection and Price Calculation

Objective: To create a basic room price calculation feature.

Work Performed:

1. Studied JavaScript functions and arithmetic operators.
2. Added room prices to the room selection dropdown.
3. Created a function to retrieve the selected room price.
4. Calculated the number of nights between two dates.
5. Calculated the estimated total booking amount.
6. Displayed the amount on the booking page.
7. Tested calculations with different room categories and durations.

Code Snapshot: Room Price Calculation

function calculateTotal() {
    let roomPrice = Number(
        document.getElementById("roomType").value
    );
    let checkin = new Date(
        document.getElementById("checkin").value
    );
    let checkout = new Date(
        document.getElementById("checkout").value
    );
    let nights = Math.ceil(
        (checkout - checkin) / (1000 * 60 * 60 * 24)
    );
    if (roomPrice > 0 && nights > 0) {
        let total = roomPrice * nights;
        document.getElementById("total").innerText =
            "Total Amount: ₹" + total;
    }
}

Learning Outcome: Learned how to perform calculations using JavaScript and display dynamic booking amounts based on customer selections.

DAY 18 – Login Page Development

Objective: To create an interactive login interface for the Hotel Management System.

Work Performed:

1. Designed the login webpage.
2. Added email and password input fields.
3. Created a login button.
4. Applied CSS styling to the login form.
5. Added basic JavaScript validation.
6. Displayed messages for empty or invalid inputs.
7. Added navigation to the registration page.

Code Snapshot: Login Validation

function validateLogin() {
    let email = document.getElementById(
        "email").value.trim();
    let password = document.getElementById(
        "password").value;
    if (email === "" || password === "") {
        alert("Please enter all details.");
    } else {
        alert("Login form validated successfully.");
    }
}

Learning Outcome: Learned to create a login interface and perform basic client-side input validation.

DAY 19 – User Registration Page

Objective: To develop the customer registration interface.

Work Performed:

1. Created a registration webpage.
2. Added name, email, password and contact fields.
3. Used appropriate HTML input types.
4. Applied CSS styling to the registration form.
5. Added JavaScript validation for required fields.
6. Checked password length.
7. Added confirmation messages.
8. Linked the registration and login pages.

Code Snapshot: Password Validation

function validatePassword() {
    let password = document.getElementById(
        "password").value;
    if (password.length < 8) {
        alert(
          "Password must contain at least 8 characters."
        );
        return false;
    }
    alert("Registration form validated.");
    return true;
}

Learning Outcome: Gained experience in creating registration forms and applying basic password validation through JavaScript.

DAY 20 – Contact Us Page and Interactive Elements

Objective: To develop the Contact Us module and improve user interaction.

Work Performed:

1. Created a Contact Us webpage.
2. Added hotel contact information.
3. Included address, email and phone number sections.
4. Designed a contact form.
5. Added name, email and message fields.
6. Used JavaScript to validate the contact form.
7. Added confirmation messages after valid submission.
8. Improved the visual appearance using CSS.

Code Snapshot: Contact Form

<form id="contactForm">
    <input type="text"
           placeholder="Your Name"
           required>
    <input type="email"
           placeholder="Your Email"
           required>
    <textarea
        placeholder="Write your message"
        required>
    </textarea>
    <button type="submit">
        Send Message
    </button>
</form>

Learning Outcome: Learned how to develop contact forms and improve communication interfaces in a website.

DAY 21 – DOM Events and Interactive User Interface

Objective: To improve the functionality of different website components using JavaScript events.

Work Performed:

1. Studied JavaScript event handling.
2. Practised click, change and submit events.
3. Used event listeners for buttons and form elements.
4. Added interactive messages.
5. Implemented dynamic content updates.
6. Improved the response of webpage elements to user actions.
7. Tested different interactions throughout the project.

Code Snapshot: Button Interaction

const button = document.getElementById("bookBtn");
button.addEventListener("click", function() {
    document.getElementById("message").innerText =
        "Thank you for choosing our hotel!";
});

Learning Outcome: Improved understanding of DOM events and learned how to create interactive frontend components.

⸻

WEEK 4 – RESPONSIVE DESIGN, TESTING AND FINALISATION

DAY 22 – Responsive Web Design Using Media Queries

Objective: To make the Hotel Management System responsive across different screen sizes.

Work Performed:

1. Studied the concept of responsive web design.
2. Learned about CSS media queries and breakpoints.
3. Adjusted the website layout for mobile devices.
4. Modified room card arrangements for smaller screens.
5. Improved navigation menu spacing.
6. Adjusted image sizes and font sizes.
7. Tested the website on different screen resolutions.

Code Snapshot: Responsive CSS

.rooms-container {
    display: grid;
    grid-template-columns:
        repeat(3, 1fr);
    gap: 20px;
}
@media (max-width: 768px) {
    .rooms-container {
        grid-template-columns: repeat(2, 1fr);
    }
}
@media (max-width: 480px) {
    .rooms-container {
        grid-template-columns: 1fr;
    }
    .navbar {
        flex-direction: column;
    }
}

Learning Outcome: Learned to create responsive layouts that adjust according to different device screen sizes.

DAY 23 – Improving UI Design and User Experience

Objective: To improve the overall user interface and usability of the website.

Work Performed:

1. Reviewed the design of all webpages.
2. Improved the colour combination and typography.
3. Added hover effects to buttons and navigation links.
4. Improved the spacing between different content sections.
5. Added borders, shadows and rounded corners to cards.
6. Improved the readability of forms and descriptions.
7. Maintained a consistent design across the website.

Code Snapshot: Button Hover Effects

.btn {
    background-color: #c49b45;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    transition: 0.3s ease;
}
.btn:hover {
    background-color: #96732f;
    transform: translateY(-3px);
}

Learning Outcome: Understood the importance of user interface design, consistency and interactive visual effects.

DAY 24 – JavaScript Debugging and Error Handling

Objective: To identify and correct errors in the frontend code.

Work Performed:

1. Studied common HTML, CSS and JavaScript errors.
2. Used Google Chrome Developer Tools.
3. Inspected webpage elements using the Elements panel.
4. Used the Console panel to identify JavaScript errors.
5. Corrected incorrect element IDs and class names.
6. Checked JavaScript functions and event listeners.
7. Tested the booking and contact forms again.
8. Improved code readability and organisation.

Code Snapshot: JavaScript Error Handling

try {
    let price = Number(
        document.getElementById("roomType").value
    );
    if (isNaN(price) || price <= 0) {
        throw new Error("Invalid room price");
    }
    console.log("Room price:", price);
} catch (error) {
    console.error("Error:", error.message);
}

Learning Outcome: Learned basic debugging techniques and understood how to identify and resolve errors using browser developer tools.

DAY 25 – Improving Form Validation and User Feedback

Objective: To improve the accuracy and usability of all website forms.

Work Performed:

1. Reviewed booking, login, registration and contact forms.
2. Added validation for required fields.
3. Improved email input validation.
4. Added password length checks.
5. Improved error and success messages.
6. Used JavaScript conditions to prevent invalid submissions.
7. Tested forms with different input combinations.

Code Snapshot: Email Validation

function validateEmail(email) {
    let pattern =
        /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!pattern.test(email)) {
        return false;
    }
    return true;
}

Learning Outcome: Improved form validation techniques and learned how to provide meaningful feedback to users.

DAY 26 – Cross-Browser and Functional Testing

Objective: To verify that the website works correctly in different browsing environments.

Work Performed:

1. Opened the website in different browsers.
2. Checked the homepage and navigation links.
3. Tested the room listing section.
4. Tested the booking form with different inputs.
5. Checked login and registration form validation.
6. Verified images and CSS styling.
7. Identified minor layout inconsistencies.
8. Corrected the errors found during testing.

Testing Activities:

Module	Testing Activity
Home	Checked layout and links
Rooms	Checked images and room cards
Booking	Tested form validation
Login	Checked required fields
Registration	Tested password validation
Contact	Tested message form
Navigation	Checked all page links

Learning Outcome: Understood the importance of functional testing and browser compatibility in frontend development.

DAY 27 – Website Performance and Code Optimisation

Objective: To improve the organisation and loading performance of the website.

Work Performed:

1. Reviewed the HTML, CSS and JavaScript files.
2. Removed unnecessary code and repeated styling.
3. Compressed and resized large images where possible.
4. Used appropriate image formats.
5. Improved the organisation of CSS classes.
6. Checked unused or unnecessary HTML elements.
7. Improved the overall code structure.
8. Tested the website after making changes.

Code Snapshot: Optimised Image Loading

<img
    src="images/deluxe-room.jpg"
    alt="Deluxe Hotel Room"
    loading="lazy"
    width="600"
    height="400"
>

Learning Outcome: Learned basic website optimisation techniques and understood how organised code and optimised images improve frontend performance.

DAY 28 – Final Integration of All Webpages

Objective: To integrate and review all the individual project modules.

Work Performed:

1. Connected all webpages through the navigation system.
2. Checked the consistency of headers and footers.
3. Verified CSS and JavaScript file connections.
4. Checked all room booking buttons.
5. Tested links between login and registration pages.
6. Reviewed all forms and interactive components.
7. Corrected any remaining linking and styling issues.
8. Performed a complete website walkthrough.

Learning Outcome: Gained practical experience in integrating multiple frontend modules into a single website.

DAY 29 – Project Documentation and Final Preparation

Objective: To prepare the completed project for submission and demonstration.

Work Performed:

1. Reviewed the complete Hotel Management System.
2. Organised all project files and folders.
3. Prepared a description of each webpage.
4. Documented the technologies used in the project.
5. Captured screenshots of important webpages.
6. Prepared the project introduction and objectives.
7. Listed the main features and limitations of the frontend application.
8. Prepared the project demonstration sequence.

Learning Outcome: Learned how to document a software project and prepare it for academic submission.

DAY 30 – Final Project Demonstration and Review

Objective: To demonstrate the completed Hotel Management System and review the skills gained during training.

Work Performed:

1. Performed a complete review of all project webpages.
2. Demonstrated the homepage and navigation system.
3. Explained the room listing and room details sections.
4. Demonstrated the booking interface and price calculation.
5. Explained the login and registration interfaces.
6. Demonstrated JavaScript form validation.
7. Explained the use of HTML5, CSS3 and JavaScript.
8. Reviewed the challenges faced during development.
9. Discussed possible future improvements to the project.

Learning Outcome: Successfully completed the frontend development project and gained practical experience in designing, developing, testing and documenting a multi-page website.

⸻

OVERALL TRAINING SUMMARY

During the 30-day industrial training period, I worked on the development of a frontend-based Hotel Management System. The main objective was to develop a user-friendly and responsive website that provides an interface for hotel-related activities.

Throughout the training, I gained practical experience with HTML5, CSS3 and JavaScript. I started by learning the basic structure of web development and gradually moved towards designing multiple webpages, creating interactive forms and implementing client-side validation.

The project included different modules such as Home, About Us, Rooms, Booking, Login, Registration and Contact Us. I used CSS Flexbox and Grid to organise webpage layouts and media queries to make the website responsive. JavaScript was used for DOM manipulation, event handling, form validation and basic room price calculations.

I also gained experience in debugging, testing, browser developer tools, code organisation and basic website optimisation.

Skills Acquired:

1. HTML5 webpage structuring.
2. CSS3 styling and layouts.
3. CSS Flexbox and Grid.
4. Responsive web design.
5. JavaScript fundamentals.
6. DOM manipulation and event handling.
7. Form validation.
8. Basic dynamic calculations.
9. Website testing and debugging.
10. Project documentation and presentation.

Conclusion:

The 30-day training helped me develop a practical understanding of frontend web development. By working on the Hotel Management System, I learned how different frontend technologies work together to create an interactive and responsive website. The training also improved my programming, problem-solving and project development skills.

Project Limitation: This project focuses exclusively on frontend development. The login, registration and booking interfaces demonstrate client-side functionality. Actual user authentication, database storage, room availability management and online payment processing are not implemented because no backend or database has been integrated.

Future Scope:

* Integration with a database for storing customer and booking information.
* Backend development for actual user authentication.
* Real-time room availability management.
* Online payment gateway integration.
* Admin dashboard for managing hotel operations.
