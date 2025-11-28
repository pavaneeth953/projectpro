# Student List - Live Search Filter

A modern React application that allows users to search and filter students by name or roll number with real-time updates.

## Features

✨ **Live Search Filtering** - Search results update as you type
🔍 **Multi-field Search** - Filter by student name or roll number
📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile
🎨 **Modern UI** - Beautiful gradient design with smooth animations
⚡ **Optimized Performance** - Uses `useMemo` for efficient filtering

## Project Structure

```
studentlist/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── SearchFilter.js      # Search input component
│   │   └── StudentsList.js      # Student display component
│   ├── data/
│   │   └── studentData.js       # Sample student data
│   ├── styles/
│   │   ├── App.css              # Main app styles
│   │   ├── SearchFilter.css     # Search component styles
│   │   ├── StudentsList.css     # Student list styles
│   │   └── index.css            # Global styles
│   ├── App.js                   # Main App component with filtering logic
│   ├── index.js                 # React entry point
│   └── index.html               # HTML template
├── package.json
└── README.md
```

## Installation

1. **Navigate to the project directory:**
   ```bash
   cd studentlist
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## Running the Application

Start the development server:
```bash
npm start
```

The application will open in your browser at `http://localhost:3000`

## How It Works

### 1. **SearchFilter Component**
- Provides an input field for users to type their search query
- Triggers `onSearchChange` callback to update the search term in real-time

### 2. **Student Data Model**
- Each student has:
  - `id`: Unique identifier
  - `name`: Full name of the student
  - `rollNumber`: Roll number or ID

### 3. **Filtering Logic (in App.js)**
- Uses `useMemo` hook to optimize filtering performance
- Searches through both `name` and `rollNumber` fields
- Case-insensitive search
- Updates UI instantly as user types

### 4. **StudentsList Component**
- Displays filtered students in a responsive grid layout
- Shows card with student avatar, name, and roll number
- Displays "No results" message when no matches found
- Shows total count of results

## Usage

1. **Search by Name**: Type any part of a student's name (e.g., "Aarav")
2. **Search by Roll Number**: Type the roll number (e.g., "CSE001")
3. **Combined Search**: Type any text that matches name or roll (e.g., "CSE" will show all CSE students)

## Performance Optimization

- **useMemo Hook**: Filtering only runs when `searchTerm` changes
- **Efficient String Matching**: Case-insensitive comparison with `.toLowerCase()`
- **Minimal Re-renders**: Component updates only when necessary

## Customization

### Adding More Students
Edit `src/data/studentData.js` and add more entries to the `STUDENTS_DATA` array:

```javascript
{ id: 21, name: "Your Name", rollNumber: "CSE021" }
```

### Changing Styles
Modify CSS files in `src/styles/`:
- `App.css` - Main layout and header/footer styles
- `SearchFilter.css` - Search input styling
- `StudentsList.css` - Student card and grid styling

### Adding More Fields
1. Update the student data structure in `studentData.js`
2. Modify the filter logic in `App.js`
3. Update the card display in `StudentsList.js`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- **React 18** - UI library
- **React Hooks** - useState, useMemo for state management and optimization
- **CSS3** - Styling and animations
- **ES6+** - Modern JavaScript

## Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## License

MIT License - Feel free to use this project for your needs.

---

**Enjoy your Student Search Portal!** 📚✨
