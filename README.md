# Web-User-Experience

Ankit Kothapalli - Books.html and books.js
books.html:

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>Book Management - Library System</title>
 <link rel="stylesheet" href="css/style.css">
</head>
<body>
<nav class="navbar">
         <div class="nav-container">
            <h1 class="logo">📚 Library Loan System</h1>
            <ul class="nav-menu">
                <li><a href="index.html">Dashboard</a></li>
                <li><a href="books.html" class="active">Books</a></li>
                <li><a href="members.html">Members</a></li>
                <li><a href="loans.html">Loans</a></li>
                <li><a href="returns.html">Returns</a></li>
            </ul>
        </div>
    </nav>

  <main class="container">
        <h2> Book Management</h2>

   <div class="form-card">
            <h3>Add New Book</h3>
            <form id="addBookForm">
                <div class="form-group">
                    <label>Title:</label>
                    <input type="text" id="bookTitle" required>
                </div>
                <div class="form-group">
                    <label>Author:</label>
                    <input type="text" id="bookAuthor" required>
                </div>
                <div class="form-group">
                    <label>ISBN:</label>
                    <input type="text" id="bookISBN" required>
                </div>
                <div class="form-group">
                    <label>Category:</label>
                    <select id="bookCategory">
                        <option value="Fiction">Fiction</option>
                        <option value="Non-Fiction">Non-Fiction</option>
                        <option value="Science">Science</option>
                        <option value="History">History</option>
                        <option value="Technology">Technology</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Total Copies:</label>
                    <input type="number" id="bookCopies" value="1" min="1">
                </div>
                <button type="submit" class="btn-primary">Add Book</button>
            </form>
        </div>
 <!-- READ Table -->
        <div class="table-card">
            <h3>Book Inventory</h3>
            <input type="text" id="searchBooks" placeholder="Search books..." class="search-input">
            <div class="table-container">
                <table id="booksTable">
                    <thead>
                        <tr><th>ID</th><th>Title</th><th>Author</th><th>ISBN</th><th>Category</th><th>Copies</th><th>Available</th><th>Actions</th></tr>
                    </thead>
                    <tbody id="booksTableBody"></tbody>
                </table>
            </div>
        </div>
    </main>

  <script src="js/config.js"></script>
  <script src="js/books.js"></script>
</body>
</html>

books.js:

// Load books on page load
document.addEventListener('DOMContentLoaded', () => {
    loadBooks();
    
  // Add book form handler
    document.getElementById('addBookForm').addEventListener('submit', addBook);
    
  // Search functionality
    document.getElementById('searchBooks').addEventListener('input', filterBooks);
});

// CREATE - Add new book
async function addBook(e) {
    e.preventDefault();
    
   const bookData = {
        title: document.getElementById('bookTitle').value,
        author: document.getElementById('bookAuthor').value,
        isbn: document.getElementById('bookISBN').value,
        category: document.getElementById('bookCategory').value,
        total_copies: parseInt(document.getElementById('bookCopies').value),
        available_copies: parseInt(document.getElementById('bookCopies').value)
    };
    
  const { data, error } = await supabaseClient
        .from('books')
        .insert([bookData])
        .select();
    
  if (error) {
        showMessage('Error adding book: ' + error.message, true);
    } else {
        showMessage('Book added successfully!');
        document.getElementById('addBookForm').reset();
        loadBooks();
    }
}

// READ - Load all books
async function loadBooks() {
    const { data, error } = await supabaseClient
        .from('books')
        .select('*')
        .order('id');
    
  if (error) {
        showMessage('Error loading books', true);
        return;
    }
    
  displayBooks(data);
}

// Display books in table
function displayBooks(books) {
    const tbody = document.getElementById('booksTableBody');
    tbody.innerHTML = '';
    
   books.forEach(book => {
        const row = tbody.insertRow();
        row.innerHTML = `
   <td>${book.id}</td>
          <td>${book.title}</td>
          <td>${book.author}</td>
            <td>${book.isbn}</td>
            <td>${book.category}</td>
            <td>${book.total_copies}</td>
            <td>${book.available_copies}</td>
            <td>
                <button class="btn-danger" onclick="deleteBook(${book.id})">Delete</button>
            </td>
        `;
    });
}

// DELETE - Remove book
async function deleteBook(id) {
    if (confirm('Are you sure you want to delete this book?')) {
        const { error } = await supabaseClient
            .from('books')
            .delete()
            .eq('id', id);
        
  if (error) {
            showMessage('Error deleting book', true);
        } else {
            showMessage('Book deleted successfully');
            loadBooks();
        }
    }
}

// Filter books by search
function filterBooks() {
    const searchTerm = document.getElementById('searchBooks').value.toLowerCase();
    const rows = document.querySelectorAll('#booksTableBody tr');
    
  rows.forEach(row => {
        const title = row.cells[1]?.textContent.toLowerCase() || '';
        const author = row.cells[2]?.textContent.toLowerCase() || '';
        const isbn = row.cells[3]?.textContent.toLowerCase() || '';
        
  if (title.includes(searchTerm) || author.includes(searchTerm) || isbn.includes(searchTerm)) {
            row.style.display = '';
        } else {
            row.style.display = 'none';
        }
    });
}

