

# 📊 Student Grade Tracker

A React-based Student Grade Tracker application built using
**Class Components**, **React Lifecycle Methods**, controlled forms,
validation, filtering, sorting, and reusable components.

##  Features

- Add new students with name and grade
- Grade validation from 0 to 100
- Inline grade editing
- Passed / Failed status calculation
- Filter students by:
  - All
  - Passed
  - Failed
- Sort students by grade
- Delete students
- Responsive user interface
- React Class Components
- React lifecycle methods:
  - `componentDidMount`
  - `componentDidUpdate`
  - `componentWillUnmount`
- Error messages for invalid input


##  Technologies Used

- React.js
- JavaScript
- React Class Components
- React Lifecycle Methods
- React Testing Library
- Jest
- PropTypes
- CSS

## 📁 Project Structure

```text
student-grade-tracker-react-main/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── AddStudentForm.js
│   │   ├── StudentItem.js
│   │   └── StudentList.js
│   │
│   ├── App.js
│   ├── App.css
│   ├── App.test.js
│   ├── index.js
│   ├── index.css
│   └── setupTests.js
│
├── screenshot/
│   └── screenshot1.png
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md


 How to Run

1. cd student-grade-tracker-react-main
2. Install dependencies
npm install
3. Start the development server
4. npm start

The application will normally be available at:

http://localhost:3000
Live Demo- https://ephemeral-wisp-ff0ceb.netlify.app/
src/screenshot/Screenshot 2026-08-19 at 6.04.53 PM.png

Run Tests

Run the automated tests with:

npm test

For a single test run:

CI=true npm test
Create Production Build
npm run build