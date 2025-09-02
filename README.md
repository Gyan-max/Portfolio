# Profile Card





## Project Structure

```
Responsive-Portfolio-Card/
├── index.html              # Main HTML structure
├── styles.css              # Modern CSS with all styling
├── src/                    # Assets folder
│   ├── 441471847_3414602648686164_1206725856652806648_n.jpeg  # Profile image
│   └── Gyan_Ranjan.pdf     # Resume PDF file
└── README.md              # Project documentation
```



## Customization Guide

###  Updating Profile Information
The profile is currently set up for Gyan Ranjan. To customize for another person:

```html
<!-- In index.html -->
<h1 class="name">Your Name</h1>
<p class="title">Your Professional Title</p>
<p class="location">Your Location</p>
```

### Changing Profile Image
Replace the image in the `src/` folder and update the path:

```html
<!-- In index.html -->
<img src="./src/your-image.jpg" alt="Your Name" class="avatar">
```

### Updating Resume
Replace `Gyan_Ranjan.pdf` in the `src/` folder with your resume:

```html
<!-- In index.html -->
<a href="./src/Your_Resume.pdf" class="resume-download" download="Your_Name_Resume.pdf">
```

### Local Development

```bash
# Using Python
python -m http.server 8000

# Using Node.js  
npx serve .

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.



## License

MIT License - feel free to use this template for your own profile card!

**Note**: Personal assets (profile image and resume) are for demonstration purposes. Replace with your own content when using this template.

---

Made with ❤️ by [Gyan Ranjan](https://github.com/Gyan-max)# Portfolio
