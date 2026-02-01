🔐 Glassmorphism Login Form

A modern Login Form UI built with HTML5 and CSS3, featuring a glassmorphism effect, floating labels, and responsive design.
This project is ideal for beginners who want to practice clean UI design or for developers who need a simple login template to integrate into larger projects.

✨ Features

Glassmorphism UI using backdrop-filter

Floating labels animation

Responsive and centered layout

Clean and modern design

Icons support with Ionicons

Fully customizable (colors, background, sizes)

🛠️ Technologies Used

HTML5

CSS3

Ionicons (for input icons)

Google Fonts (Poppins) (optional but recommended)

📁 Project Structure
login-form/
│
├── index.html        # Main HTML file
├── style.css         # Stylesheet
├── images/
│   └── 11.jpeg       # Background image
└── README.md         # Documentation
🚀 How to Use
1️⃣ Clone the Repository
git clone https://github.com/your-username/login-form.git
2️⃣ Open the Project

Navigate to the folder and open index.html in your browser:

cd login-form

You can simply double-click index.html or use a local server.

🧩 HTML Explanation

The form includes:

Email input

Password input

“Remember me” checkbox

“Forgot password” link

Login button

Register link

Example:

<div class="inputbox">
    <ion-icon name="mail-outline"></ion-icon>
    <input type="email" required />
    <label>Email</label>
</div>

✔ Floating labels are controlled using CSS :focus and :valid.

🎨 CSS Highlights
Glassmorphism Effect
section {
    backdrop-filter: blur(55px);
    background-color: transparent;
    border: 2px solid rgba(255, 255, 255, 0.5);
}
Floating Labels
.inputbox input:focus ~ label,
.inputbox input:valid ~ label {
    top: -5px;
}
Background Image
body {
    background-image: url(/images/11.jpeg);
    background-size: cover;
    background-position: center;
}
🖼️ Customization Guide
🔹 Change Background Image

Replace images/11.jpeg with your own image and update the path if needed.

🔹 Change Colors

You can easily change text and border colors:

color: #fff;
border-bottom: 2px solid #fff;
🔹 Change Font

Add Google Fonts in <head>:

<link href="https://fonts.googleapis.com/css2?family=Poppins&display=swap" rel="stylesheet">
⚠️ Important Notes

This project is UI only (no backend or authentication logic).

You must include Ionicons CDN for icons to work:

<script type="module" src="https://unpkg.com/ionicons@7.1.0/dist/ionicons/ionicons.esm.js"></script>
<script nomodule src="https://unpkg.com/ionicons@7.1.0/dist/ionicons/ionicons.js"></script>

Add this before closing </body>.

📱 Responsive Design

The layout uses:

flexbox

min-height: 100vh

max-width container

It works well on desktop and mobile devices.

📌 Possible Improvements

Add JavaScript validation

Connect to a backend (PHP, Node.js, Firebase, etc.)

Add dark/light mode toggle

Animate button loading state

📄 License

This project is open-source and free to use for personal and educational purposes.
