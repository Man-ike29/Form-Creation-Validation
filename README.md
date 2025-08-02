# Form Creation Validation, User Data Display & To-Do List

A collection of interactive web applications demonstrating form validation, API data fetching, and advanced DOM manipulation using HTML, CSS, and JavaScript.

## Projects Included

### 1. User Registration Form with Validation
- **Username Validation**: Must be at least 3 characters long
- **Email Validation**: Must contain both '@' and '.' characters
- **Password Validation**: Must be at least 8 characters long
- **Real-time Feedback**: Displays success or error messages upon form submission
- **Responsive Design**: Clean and modern UI with hover effects

### 2. User Data Display Application
- **Asynchronous Data Fetching**: Fetches user data from JSONPlaceholder API
- **Dynamic User List**: Displays user names in a styled list
- **Error Handling**: Shows error messages for failed API requests
- **Loading States**: Provides user feedback during data loading

### 3. To-Do List Application
- **Add Tasks**: Users can add new tasks to their to-do list
- **Remove Tasks**: Each task has a remove button for deletion
- **Dynamic DOM Manipulation**: Tasks are created and removed dynamically
- **Keyboard Support**: Tasks can be added by pressing Enter key
- **Input Validation**: Prevents adding empty tasks

## Files

### Registration Form Application
- `index.html` - Main HTML structure with the registration form
- `style.css` - CSS styling for the form and feedback messages
- `script.js` - JavaScript validation logic with DOM manipulation

### User Data Display Application
- `fetch-data.html` - HTML structure for displaying user data
- `fetch-data.css` - CSS styling for the user list interface
- `fetch-data.js` - JavaScript functionality for API data fetching

### To-Do List Application
- `todo.html` - HTML structure for the to-do list interface
- `todo-styles.css` - CSS styling for the to-do list and tasks
- `todo-script.js` - JavaScript functionality for task management

## How to Use

### Registration Form
1. Open `index.html` in a web browser
2. Fill out the registration form
3. Click "Register" to validate the inputs
4. View success or error messages based on validation results

### User Data Display
1. Open `fetch-data.html` in a web browser
2. Wait for the application to load user data from the API
3. View the list of user names fetched from JSONPlaceholder
4. If there's an error, an error message will be displayed

### To-Do List
1. Open `todo.html` in a web browser
2. Enter a task in the input field
3. Click "Add Task" or press Enter to add the task
4. Click "Remove" button next to any task to delete it
5. Tasks are displayed in a clean, organized list

## Validation Rules

- **Username**: Minimum 3 characters
- **Email**: Must include '@' and '.' symbols
- **Password**: Minimum 8 characters
- **Tasks**: Cannot be empty or contain only whitespace

## JavaScript Features

### Form Validation Features
- Input validation using string methods and conditions
- DOM manipulation for feedback display
- Event handling for form submission

### API Data Fetching Features
- `fetchUserData()` async function for API data retrieval
- Fetch API usage with async/await syntax
- Try-catch error handling for network requests
- Dynamic DOM manipulation to display user list
- Loading states and error messages

### To-Do List Features
- `addTask()` function for creating new tasks
- Advanced DOM manipulation with `createElement()` and `appendChild()`
- Event listeners for both click and keypress events
- Dynamic task removal with onclick event handlers
- Input validation and user feedback with alerts
- DOMContentLoaded event handling

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Fetch API
- JSONPlaceholder API (https://jsonplaceholder.typicode.com/users)
- Advanced DOM Manipulation