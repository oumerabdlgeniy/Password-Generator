# Password-Generator


A simple and responsive **Password Generator** built using **HTML, CSS, and JavaScript**. The application allows users to create random passwords based on their selected options and provides a password-strength indicator.

## Features

* Generate random passwords
* Choose password length from **6 to 24 characters**
* Include or exclude:

  * Uppercase letters
  * Lowercase letters
  * Numbers
  * Symbols
* Copy the generated password to the clipboard
* Display password strength:

  * Weak
  * Medium
  * Strong
* Responsive design for different screen sizes
* Interactive password-strength meter

## Technologies Used

* **HTML5** — Structure of the application
* **CSS3** — Styling and responsive design
* **JavaScript** — Password generation, clipboard functionality, and strength calculation
* **Font Awesome** — Icons
* **Google Fonts (Montserrat)** — Typography

## Project Structure

```text
password-generator/
│
├── index.html
├── style.css
└── script.js
```

## How It Works

The user selects the desired password length and character types.

JavaScript then:

1. Collects the selected options.
2. Creates a character set based on those options.
3. Selects random characters using `Math.random()`.
4. Creates the password.
5. Displays the generated password.
6. Calculates its strength.
7. Allows the user to copy it to the clipboard.

## Password Strength

The strength meter evaluates the password based on:

* Password length
* Uppercase letters
* Lowercase letters
* Numbers
* Symbols

The password is categorized as:

| Score        | Strength |
| ------------ | -------- |
| Less than 40 | Weak     |
| 40–69        | Medium   |
| 70–100       | Strong   |

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/password-generator.git
```

Move into the project folder:

```bash
cd password-generator
```

Open `index.html` in your browser.

Alternatively, open the project folder in **VS Code** and use the **Live Server** extension.

## Usage

1. Select the password length.
2. Select the character types you want.
3. Click **Generate Password**.
4. Click the copy icon to copy the password.
5. Check the strength indicator.

## Future Improvements

* Add an option to exclude similar characters.
* Improve password-strength calculation.
* Add a password history feature.
* Add dark mode.
* Add a visual notification when the password is copied.

## Author

**Abdlgeniy Oumer**

Computer Science Student
Wolkite University

## License

This project is created for educational and personal learning purposes.
