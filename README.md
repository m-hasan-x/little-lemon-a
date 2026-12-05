# Little Lemon Restaurant App

This project was built as the final capstone for the **Meta Front-End Developer Professional Certificate** on Coursera. 

It is a responsive web application for the Little Lemon restaurant built using React, JavaScript, HTML5, and CSS3. Users can explore the homepage—which features restaurant details, weekly specials, and customer reviews—and book a table by selecting a date, available time slot, number of guests, and occasion, followed by a booking confirmation page.

Instead of Create React App, this project uses **Vite** for faster development and a modern React workflow.

## Table of Contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [Key Features & What I Learned](#key-features--what-i-learned)
  - [Current Limitations](#current-limitations)
  - [Future Improvements](#future-improvements)
- [Author](#author)

## Overview

### Screenshots

#### Desktop
![](./project-screenshots/desktop-screenshot.png)

#### Mobile
![](./project-screenshots/mobile-screenshot.png)

### Links

- **GitHub Repository:** [little-lemon-a](https://github.com/m-hasan-x/little-lemon-a)
- **Live Site:** [Add your Netlify/GitHub Pages live URL here]

## My Process

### Built With

- React
- React Router
- JavaScript (ES6+)
- HTML5 & CSS3 (Flexbox & Grid)
- Vite & Vitest

### Key Features & What I Learned

- **Component Architecture:** Organized the app into modular, reusable components such as `Header`, `Footer`, `Homepage`, `FoodCard`, and `ReviewCard`, rendering dynamic data with `.map()`.
- **Table Reservation System:** Managed form inputs with `useState` and dynamic time slots with `useReducer`, integrating `fetchAPI()` and `submitAPI()` to handle date-based availability and booking submissions.
- **Form Validation & Accessibility:** Prevented past-date selections, enforced a 1–10 guest limit with real-time validation messages, and added semantic HTML and ARIA attributes for better screen-reader and keyboard accessibility.
- **Client-Side Routing:** Used `BrowserRouter`, `Routes`, `useNavigate`, and `useLocation` to handle smooth navigation and pass reservation data to the confirmation page.
- **Responsive Design & Testing:** Styled layouts across desktop and mobile screens using CSS Grid and Flexbox, and verified form behavior using Vitest and React Testing Library.

### Current Limitations

- Currently, only the **Home**, **Reservations**, and **Reserve a Table** navigation paths are active; other menu, order delivery, and social media links serve as layout placeholders.
- The booking form collects basic reservation details and does not yet include customer contact fields (such as name, email, or phone number).

### Future Improvements

- Extend the reservation form into a multi-step checkout to capture customer contact details.
- Build out the full interactive **Menu** and **Order Online** pages.

## Author

- **Name:** Maksudul Hasan
- **GitHub:** [@m-hasan-x](https://github.com/m-hasan-x)
- **LinkedIn:** [Maksudul Hasan](https://www.linkedin.com/in/maksudul-x/)
