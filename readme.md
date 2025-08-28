# Recipe Selector Web Application(Old Homework Assignment)

## Overview
This is a simple PHP-based web application that allows users to select and view recipes from a dropdown menu. The application dynamically loads recipe content based on user selection.

## Features
- Displays a dropdown menu of available recipes
- Loads selected recipe content from individual HTML files
- Uses basic XSS prevention with HTML escaping
- Responsive design with CSS styling
- Simple form submission using GET method

## Files
- `include.php`: Main PHP file containing the application logic
- `simple.css`: CSS stylesheet for basic styling
- `pages/`: Directory containing individual recipe HTML files
  - `citrus_salmon.html`
  - `mediterranian_pasta.html`
  - `sunset_risotto.html`
  - `tropical_tacos.html`

## Setup Instructions
1. Place all files in your web server's root directory
2. Ensure the `pages/` directory contains the recipe HTML files
3. Make sure PHP is installed and configured on your web server
4. Access `include.php` through your web browser

## Usage
1. Open the application in a web browser
2. Select a recipe from the dropdown menu
3. Click "Submit!" to view the recipe content
4. The selected recipe's HTML content will be displayed below the form

## Security Features
- Uses `htmlspecialchars()` to prevent XSS attacks
- Validates page selection against predefined array of valid pages

## Requirements
- PHP 7.0 or higher
- Web server (Apache, Nginx, etc.)
- Web browser

## Notes
- Recipe content files should be valid HTML
- The application assumes all recipe files exist in the `pages/` directory
- Basic error handling is implemented for invalid page selections