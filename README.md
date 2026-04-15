AARI Water Solutions
A modern, responsive website for AARI Water Solutions — specialists in water treatment and glass works.

Features:

* Mobile-friendly responsive design
* Smooth animations using GSAP
* Dynamic project gallery
* Functional contact form with server-side support

Technologies Used:
Frontend: HTML, CSS, JavaScript, GSAP, Font Awesome, Google Fonts
Backend: Java 17, Jetty Embedded Server, Java Servlets, Jackson for JSON

Getting Started:

1. Clone the repository:
   git clone [your-repo-url]
   cd aari-water-solutions

2. Build the project:
   mvn clean package

3. Run the application:
   mvn jetty:run

4. Open your browser and go to:
   [http://localhost:8080](http://localhost:8080)

Project Structure:
src/

* java/org/example/

  * Application.java
  * servlets/ContactServlet.java
* webapp/

  * css/styles.css
  * js/main.js
  * images/
  * 
  * index.html

Customization:

* To add new projects: edit the projects array in js/main.js
* To change colors or styles: update the CSS variables in css/styles.css under :root

Contact Form:
Submissions are currently printed to the server console. You can update ContactServlet.java to send emails or store data in a database.

License:
This project is licensed under the MIT License.

Acknowledgments:
Thanks to GSAP, Font Awesome, and Google Fonts for their awesome tools.

