# Color-Blindness-Simulator
The Color Blindness Simulator is a frontend web application built with HTML, CSS, and JavaScript. Users can upload an image and view how it appears under different types of color vision deficiencies, including Protanopia, Deuteranopia, Tritanopia, and Achromatopsia. The app provides side-by-side comparison with an intuitive, responsive interface.

Protanopia and Deuteranopia: These are forms of red-green color blindness. 
Protanopia involves the absence of L-cones (red sensitive), while Deuteranopia involves the absence of M-cones (green sensitive). 
These tests often include plates where individuals with these conditions will see a different number than someone with trichromatic vision.
Tritanopia: This involves a difficulty in distinguishing blue-yellow hues due to the absence of S-cones. 
Testing for this often requires specialized plates or Farnsworth-Munsell 100 hue tests, as traditional Ishihara plates primarily target red-green deficiencies.
Achromatopsia: This is a rare, total color blindness where the individual perceives the world in shades of gray.

This project is a Frontend-only application using HTML, CSS, and JavaScript.
Technologies Used
HTML5 – Page structure and image upload.
CSS3 – Styling, layout, buttons, and responsive design.
JavaScript (ES6) – Image processing, color blindness simulation, mode switching, and comparison.
Features
 Upload an image
 Preview the original image
 Simulate:
Protanopia (Red blindness)
Deuteranopia (Green blindness)
Tritanopia (Blue blindness)
Achromatopsia (Complete color blindness)
 Switch between simulation modes
 Compare Original vs Simulated image side by side
 Responsive and easy-to-use interface
 Reset image
Project Structure
Color-Blindness-Simulator/
│── index.html
│── style.css
│── script.js

Or combine everything into one index.html file.

How It Works
User uploads an image.
The original image is displayed.
JavaScript draws the image on an HTML5 <canvas>.
When the user selects a color blindness mode, JavaScript modifies the RGB values of every pixel using transformation matrices to simulate that type of color vision deficiency.
The processed image is displayed beside the original for comparison.
Languages Used
HTML5
CSS3
JavaScript (Canvas API)
