## **1st ASSIGNMENT**



**1.Difference between HTTP and HTTPS.**



Answer- **HTTP (HyperText Transfer Protocol):**

i)Data is sent in plain text

ii)Anyone intercepting the traffic can read or modify it

iii)No verification of the website’s identity

iv)URLs start with http://



**HTTPS (HyperText Transfer Protocol Secure):**

i)Data is encrypted using SSL/TLS

ii)Protects against eavesdropping and tampering

iii)Verifies the website’s identity with a digital certificate

iv)URLs start with https://



**2.Define web architecture.**

Answer- Web architecture is the overall structure and design of a web system that defines how its components interact to deliver content and services over the internet.

**Core components of web architecture:**

1\.**Client:**

i)Usually a web browser (Chrome, Firefox, mobile apps)

ii)Sends requests (HTTP/HTTPS) and displays responses

**2)Web Server:**

i)Receives client requests

ii)Serves web pages or APIs (e.g., Apache, Nginx)

**3)Application Server:**

i)Contains business logic

ii)Processes requests and generates dynamic content

**4)Database:**

i)Stores and manages data

Examples: MySQL, PostgreSQL, MongoDB

**5)Network \& Protocols:**

i)HTTP/HTTPS, TCP/IP, DNS

ii)Enable communication between components



**Common types of web architecture**

**1-tier:** Everything on one system (very simple apps)

**2-tier:** Client ↔ Server

**3-tier:** Client ↔ Application Server ↔ Database (most common)

**Microservices:** Independent services communicating via APIs



**Why web architecture matters?**

**Performance** – faster response times

**Scalability** – handles more users

**Security** – protects data and users

**Maintainability** – easier updates and debugging





**3)Difference between ARIA and WA ARIA.**

Answer- ***ARIA (Accessible Rich Internet Applications)***:

&nbsp;It is commonly used in informal term that developers use to describe accessibility attributes applied to web elements. It represents the general concept of adding roles, states, and properties to HTML to improve accessibility for dynamic and interactive web content. ARIA is widely referenced in everyday development discussions, tutorials, and documentation as a shorthand name.



***WAI-ARIA (Web Accessibility Initiative*** ***– Accessible Rich Internet Applications)***:

It is the official accessibility specification developed and maintained by the \*\*World Wide Web Consortium (W3C)\*\* under its Web Accessibility Initiative. It provides the formal rules and standards that define how ARIA roles, states, and properties should be implemented so that assistive technologies can accurately interpret web content. While ARIA is the casual term, WAI-ARIA is the authoritative and standardized version.





**4)Create portfolio.**

Answer- A portfolio is a personal collection of work and information that showcases an individual’s skills, projects, achievements, and experience, commonly used by students and professionals. To create a portfolio, first define its purpose (academic, professional, or creative) and gather relevant content such as a brief introduction, resume details, skills, projects, certifications, and contact information. Clear organization and simple navigation are important so visitors can easily understand your profile.



A portfolio can be created either offline (as a document or PDF) or online (as a website). An online portfolio typically includes sections like Home, About Me, Skills, Projects, and Contact, and is built using tools such as HTML/CSS, website builders, or portfolio platforms. A well-designed portfolio helps demonstrate abilities, build credibility, and improve career or academic opportunities.



**5)Behind the screen how web works.**

Answer- Behind the screen, the web works through a series of steps that happen in just a few seconds when a user enters a website address in a browser. First, the browser sends a request to a \*\*DNS (Domain Name System)\*\* server to translate the website name (like `www.example.com`) into an IP address. Once the IP address is found, the browser establishes a connection with the web server using HTTP or HTTPS.

Next, the browser sends an HTTP/HTTPS request to the server asking for the webpage. The server processes this request, interacts with the 

application logic and database if needed, and then sends a response back containing HTML, CSS, JavaScript, and other resources. The browser interprets these files, builds the page layout, runs scripts, and displays the final webpage on the screen for the user.



**6)Define CDN.**

Answer- A *CDN(Content Delivery Network)* is a system of distributed servers located in different geographic locations that work together to deliver web content to users more efficiently. Instead of serving content from a single server, a CDN delivers data from the server closest to the user, reducing delay and improving loading speed.

CDNs help improve website performance, availability, and security by caching content such as images, videos, and web pages, reducing server load, and protecting against attacks like DDoS. They are widely used for fast and reliable content delivery on modern websites and applications.



**7)Define DNS.**

Answer- *DNS (Domain Name System)* is like the phonebook of the internet. It translates human-readable domain names (like `www.example.com`) into machine-readable IP addresses (like `192.168.1.1`) that computers use to locate each other on the internet.

When you type a website address in your browser, the DNS server looks up the corresponding IP address and directs your request to the correct web server. Without DNS, users would have to remember long numeric IP addresses instead of simple domain names, making the web far less user-friendly.





## 2nd ASSIGNMENT



**1)Explain what is the smallest js file which you can execute in web.**

Answer- The smallest JavaScript file you can execute in a web browser can be extremely tiny—even a single character. Technically, the minimum requirement is an empty JavaScript file or a file containing valid JavaScript code that does nothing.

*For example:*

> // empty file is valid



*A single statement like:*

> console.log("");

1. An empty file is syntactically valid JavaScript, so the browser can execute it without errors.

2\) A one-line file like console.log(""); produces a visible effect (logs an empty string to the console) but is still very small in size.





## 3rd ASSIGNMENT



**1)How arithmetic operators and concatenation works in browser.**

Answer- ***1. Arithmetic Operators:***

Arithmetic operators in JavaScript perform mathematical operations on numbers. Common ones are:

**Operator	Meaning**

\+	        Addition

\-	        Subtraction

\*	        Multiplication

/	        Division

%	        Modulus (remainder)

\*\*	        Exponentiation



**How it works in the browser when you write code like:**

let a = 5;

let b = 3;

console.log(a + b); // 8





**2. Concatenation**

Concatenation is joining strings together using the + operator.

Example:

let firstName = "John";

let lastName = "Doe";

console.log(firstName + " " + lastName); // John Doe



***How it works in the browser:***

When one of the operands of + is a string, JavaScript converts the other operand to a string and joins them.

This is why:

console.log("5" + 2); // "52" (number 2 becomes string)

console.log(5 + "2"); // "52"

console.log(5 + 2);   // 7 (both numbers → arithmetic addition)



Arithmetic operators (+, -, \*, /) work on numbers to calculate results.

\+ can also concatenate strings. If either operand is a string, the browser converts the other to a string and joins them.

Browser uses type coercion rules to decide whether + is addition or concatenation.





**2)Programs on if, if else, nested if, switch. looping conditions.for loop example (date)....complete object. execute 7 programs on each condition( eg. if condition 7 programs).**

Answer- 

###### 1\. if condition

 **1. Check if number is positive**

let num = 10;

if (num > 0) {

&nbsp; console.log("Number is positive");

}



 **2. Check if today is Sunday**

let today = new Date().getDay();

if (today === 0) {

&nbsp; console.log("Today is Sunday");

}



 **3. Check if string is empty**

let name = "";

if (name === "") {

&nbsp; console.log("Name is empty");

}



 **4. Check if temperature is above 30**

let temp = 35;

if (temp > 30) {

&nbsp; console.log("It's hot outside");

}



 **5. Check if a number is even**

let n = 8;

if (n % 2 === 0) {

&nbsp; console.log("Number is even");

}



 **6. Check if a person is adult**

let age = 20;

if (age >= 18) {

&nbsp; console.log("You are an adult");

}



 **7. Check if today is weekend**

if (today === 0 || today === 6) {

&nbsp; console.log("It's weekend!");

}



###### ***2. if-else condition***

Answer- 

**1. Check if number is positive or negative**

let num1 = -5;

if (num1 > 0) {

&nbsp; console.log("Positive");

} else {

&nbsp; console.log("Negative or zero");

}



 **2. Check if person can vote**

let age1 = 16;

if (age1 >= 18) {

&nbsp; console.log("Can vote");

} else {

&nbsp; console.log("Cannot vote");

}



 **3. Check if today is weekday or weekend**

if (today === 0 || today === 6) {

&nbsp; console.log("Weekend");

} else {

&nbsp; console.log("Weekday");

}



 **4. Check if number is even or odd**

let num2 = 7;

if (num2 % 2 === 0) {

&nbsp; console.log("Even");

} else {

&nbsp; console.log("Odd");

}



 **5. Check temperature**

let temp1 = 25;

if (temp1 > 30) {

&nbsp; console.log("Hot");

} else {

&nbsp; console.log("Cool");

}



 **6. Login check**

let user = "admin";

if (user === "admin") {

&nbsp; console.log("Welcome Admin");

} else {

&nbsp; console.log("Access Denied");

}



 **7. Check for empty input**

let input = "Hello";

if (input === "") {

&nbsp; console.log("Input is empty");

} else {

&nbsp; console.log("Input is valid");

}





###### 3\. Nested if

Answer-

&nbsp;**1. Check grade**

let marks = 85;

if (marks >= 50) {

&nbsp; if (marks >= 90) {

&nbsp;   console.log("Grade A");

&nbsp; } else {

&nbsp;   console.log("Grade B");

&nbsp; }

} else {

&nbsp; console.log("Failed");

}



&nbsp;**2. Check age and gender**

let age2 = 20;

let gender = "female";

if (age2 >= 18) {

&nbsp; if (gender === "male") {

&nbsp;   console.log("Adult Male");

&nbsp; } else {

&nbsp;   console.log("Adult Female");

&nbsp; }

} else {

&nbsp; console.log("Minor");

}



&nbsp;**3. Check number positive, negative, or zero**

let num3 = 0;

if (num3 > 0) {

&nbsp; console.log("Positive");

} else {

&nbsp; if (num3 < 0) {

&nbsp;   console.log("Negative");

&nbsp; } else {

&nbsp;   console.log("Zero");

&nbsp; }

}



&nbsp;**4. Check season by month**

let month = new Date().getMonth() + 1;

if (month >= 3 \&\& month <= 5) {

&nbsp; console.log("Spring");

} else {

&nbsp; if (month >= 6 \&\& month <= 8) {

&nbsp;   console.log("Summer");

&nbsp; } else {

&nbsp;   console.log("Other season");

&nbsp; }

}



&nbsp;**5. Nested login check**

let username = "admin";

let password = "1234";

if (username === "admin") {

&nbsp; if (password === "1234") {

&nbsp;   console.log("Login Successful");

&nbsp; } else {

&nbsp;   console.log("Wrong Password");

&nbsp; }

} else {

&nbsp; console.log("Invalid User");

}



&nbsp;**6. Nested number check**

let x = 15;

if (x > 10) {

&nbsp; if (x < 20) {

&nbsp;   console.log("x is between 10 and 20");

&nbsp; }

}



&nbsp;**7. Check age groups**

let age3 = 12;

if (age3 < 13) {

&nbsp; console.log("Child");

} else {

&nbsp; if (age3 < 20) {

&nbsp;   console.log("Teenager");

&nbsp; } else {

&nbsp;   console.log("Adult");

&nbsp; }

}



###### 4\. switch statement

Answer- 

&nbsp;**1. Day of the week**

switch (today) {

&nbsp; case 0:

&nbsp;   console.log("Sunday");

&nbsp;   break;

&nbsp; case 1:

&nbsp;   console.log("Monday");

&nbsp;   break;

&nbsp; default:

&nbsp;   console.log("Other day");

}



&nbsp;**2. Month name**

let monthNum = new Date().getMonth() + 1;

switch (monthNum) {

&nbsp; case 1:

&nbsp;   console.log("January"); break;

&nbsp; case 2:

&nbsp;   console.log("February"); break;

&nbsp; case 3:

&nbsp;   console.log("March"); break;

&nbsp; default:

&nbsp;   console.log("Other month");

}



&nbsp;**3. Traffic light**

let color = "red";

switch (color) {

&nbsp; case "red": console.log("Stop"); break;

&nbsp; case "yellow": console.log("Ready"); break;

&nbsp; case "green": console.log("Go"); break;

&nbsp; default: console.log("Invalid color");

}



&nbsp;**4. Simple calculator**

let operator = "+";

let a = 5, b = 3;

switch(operator) {

&nbsp; case "+": console.log(a+b); break;

&nbsp; case "-": console.log(a-b); break;

&nbsp; case "\*": console.log(a\*b); break;

&nbsp; case "/": console.log(a/b); break;

&nbsp; default: console.log("Invalid operator");

}



&nbsp;**5. Grade check**

let grade = "B";

switch(grade) {

&nbsp; case "A": console.log("Excellent"); break;

&nbsp; case "B": console.log("Good"); break;

&nbsp; case "C": console.log("Average"); break;

&nbsp; default: console.log("Needs Improvement");

}



 **6. Weekend or weekday**

switch(today) {

&nbsp; case 0:

&nbsp; case 6:

&nbsp;   console.log("Weekend"); break;

&nbsp; default:

&nbsp;   console.log("Weekday");

}



&nbsp;**7. Fruit price**

let fruit = "Apple";

switch(fruit) {

&nbsp; case "Apple": console.log("$2"); break;

&nbsp; case "Banana": console.log("$1"); break;

&nbsp; default: console.log("Unknown fruit");

}





###### 5\. for loop

Answer-

&nbsp;**1. Print numbers 1 to 5**

for (let i=1; i<=5; i++) {

&nbsp; console.log(i);

}



&nbsp;**2. Print even numbers 2 to 10**

for (let i=2; i<=10; i+=2) {

&nbsp; console.log(i);

}



&nbsp;**3. Sum of first 5 numbers**

let sum = 0;

for (let i=1; i<=5; i++) {

&nbsp; sum += i;

}

console.log("Sum:", sum);



&nbsp;**4. Print array elements**

let arr = \["Apple","Banana","Cherry"];

for (let i=0; i<arr.length; i++) {

&nbsp; console.log(arr\[i]);

}



&nbsp;**5. Countdown from 5**

for (let i=5; i>0; i--) {

&nbsp; console.log(i);

}

4

&nbsp;**6. Print multiplication table of 3**

for (let i=1; i<=10; i++) {

&nbsp; console.log("3 x", i, "=", 3\*i);

}



&nbsp;**7. Loop through dates of current month**

let date = new Date();

let daysInMonth = new Date(date.getFullYear(), date.getMonth()+1, 0).getDate();

for (let i=1; i<=daysInMonth; i++) {

&nbsp; console.log("Day:", i);

}



## 

### 4th ASSIGNMENT



**1)Execute do while 7 program, math object, function structure execution.**

Answer-

###### 1\. do…while loop(7 programs)

###### Answer-

&nbsp;**1. Print numbers 1 to 5**

let i = 1;

do {

&nbsp; console.log(i);

&nbsp; i++;

} while (i <= 5);



&nbsp;**2. Print even numbers 2 to 10**

i = 2;

do {

&nbsp; console.log(i);

&nbsp; i += 2;

} while (i <= 10);



&nbsp;**3. Sum of first 5 numbers**

i = 1;

let sum = 0;

do {

&nbsp; sum += i;

&nbsp; i++;

} while (i <= 5);

console.log("Sum:", sum);



&nbsp;**4. Countdown from 5**

i = 5;

do {

&nbsp; console.log(i);

&nbsp; i--;

} while (i > 0);



&nbsp;**5. Print array elements**

let fruits = \["Apple", "Banana", "Cherry"];

i = 0;

do {

&nbsp; console.log(fruits\[i]);

&nbsp; i++;

} while (i < fruits.length);



&nbsp;**6. Multiply numbers by 2 (1 to 5)**

i = 1;

do {

&nbsp; console.log(i, "\* 2 =", i\*2);

&nbsp; i++;

} while (i <= 5);



&nbsp;**7. Print first 5 odd numbers**

i = 1;

let count = 0;

do {

&nbsp; if (i % 2 !== 0) {

&nbsp;   console.log(i);

&nbsp;   count++;

&nbsp; }

&nbsp; i++;

} while (count < 5);



###### 2\. Math Object – Examples

&nbsp;**1. Math.PI**

console.log("PI:", Math.PI);

**2. Math.round**

console.log("Round 4.6:", Math.round(4.6));

**3. Math.ceil**

console.log("Ceil 4.1:", Math.ceil(4.1));

**4. Math.floor**

console.log("Floor 4.9:", Math.floor(4.9));

&nbsp;**5. Math.sqrt**

console.log("Square root of 16:", Math.sqrt(16));

&nbsp;**6. Math.pow**

console.log("2^3 =", Math.pow(2,3));

&nbsp;**7. Math.random (0 to 10)**

let randomNum = Math.floor(Math.random() \* 11);

console.log("Random number 0-10:", randomNum);



###### 3\. Function Structure and Execution – Examples

###### &nbsp;1. Function with no parameter

function greet() {

&nbsp; console.log("Hello!");

}

greet();

&nbsp;**2. Function with parameter**

function greetPerson(name) {

&nbsp; console.log("Hello, " + name + "!");

}

greetPerson("Alice");

&nbsp;**3. Function returning value**

function add(a, b) {

&nbsp; return a + b;

}

console.log("5 + 3 =", add(5,3));

**4. Function expression**

let multiply = function(x, y) {

&nbsp; return x \* y;

};

console.log("3 \* 4 =", multiply(3,4));

**5. Arrow function**

let square = x => x\*x;

console.log("Square of 5:", square(5));

&nbsp;**6. Function calling another function**

function double(num) {

&nbsp; return num\*2;

}

function doubleThenAddOne(num) {

&nbsp; return double(num)+1;

}

console.log(doubleThenAddOne(4)); // 9

&nbsp;**7. Function with default parameter**

function greetWithDefault(name="Guest") {

&nbsp; console.log("Welcome, " + name);

}

greetWithDefault();

greetWithDefault("John");





#### 5th ASSIGNMENT



###### **1)Create an array in all the ways, work them throw all the loops.**

Answer-

**1. Creating Arrays in JavaScript**

*a) Using Array literal*

let fruits = \["Apple", "Banana", "Cherry"];



*b) Using Array constructor*

let numbers = new Array(1, 2, 3, 4, 5);



*c) Using Array.of()*

let colors = Array.of("Red", "Green", "Blue");



*d) Using Array.from()*

let letters = Array.from("HELLO"); // \['H','E','L','L','O']



*e) Empty array and filling later*

let emptyArray = \[];

emptyArray\[0] = "First";



###### 2\. Looping through Arrays

*a) for loop*

emptyArray\[1] = "Second";

console.log("Using for loop:");

for (let i = 0; i < fruits.length; i++) {

&nbsp; console.log(fruits\[i]);

}



*b) while loop*

console.log("Using while loop:");

let i = 0;

while (i < numbers.length) {

&nbsp; console.log(numbers\[i]);

&nbsp; i++;

}



*c) do…while loop*

console.log("Using do…while loop:");

i = 0;

do {

&nbsp; console.log(colors\[i]);

&nbsp; i++;

} while (i < colors.length);



*d) for…of loop (ES6)*

console.log("Using for…of loop:");

for (let color of colors) {

&nbsp; console.log(color);

}



*e) for…in loop*

console.log("Using for…in loop:");

for (let index in letters) {

&nbsp; console.log(index, letters\[index]);

}



*f) forEach method*

console.log("Using forEach method:");

fruits.forEach(function(fruit, index) {

&nbsp; console.log(index, fruit);

});



###### **2)Explore map(),for each(), filter(),sort() reader**

Answer-

**1. map()**

i)Purpose: Creates a new array by applying a function to each element of an existing array.

ii)Does not modify the original array.

let numbers = \[1, 2, 3, 4, 5];



&nbsp;Multiply each number by 2

let doubled = numbers.map(num => num \* 2);



console.log("Original:", numbers); // \[1,2,3,4,5]

console.log("Doubled:", doubled);  // \[2,4,6,8,10]



**2. forEach()**

i)Purpose: Executes a function for each element of the array.

ii)Does not return a new array, mostly used for side effects (e.g., printing).



let fruits = \["Apple", "Banana", "Cherry"];



fruits.forEach((fruit, index) => {

&nbsp; console.log(index, fruit);

});





**3. filter()**

i)Purpose: Creates a new array containing only elements that pass a condition.



let numbers2 = \[10, 15, 20, 25, 30];



&nbsp;Filter numbers greater than 20

let filtered = numbers2.filter(num => num > 20);



console.log(filtered); // \[25,30]



**4. sort()**

i)Purpose: Sorts the elements of an array.

ii)Modifies the original array.



let names = \["John", "Alice", "Bob"];

names.sort(); // Alphabetical sort

console.log(names); // \["Alice","Bob","John"]



let numbers3 = \[40, 100, 1, 5];

numbers3.sort((a, b) => a - b); // Numeric ascending

console.log(numbers3); // \[1,5,40,100]



###### **3)Complete DOM manipulation.**

Answer- DOM Manipulation is the process of using JavaScript to access, change, add, or remove elements in an HTML document through the Document Object Model (DOM).

It allows web pages to become dynamic and interactive by modifying content, structure, styles, and attributes in response to user actions or events.



###### 4)Event Key mouse, add event keys property.

Answer- **1. Keyboard Events**

Common keyboard events:

i)keydown – when a key is pressed down

ii)keypress – when a key is pressed (deprecated in modern browsers)

iii)keyup – when a key is released



**Example: Detect which key is pressed**

document.addEventListener("keydown", function(event) {

&nbsp;   console.log("Key pressed:", event.key); // Shows the key value

&nbsp;   console.log("Key code:", event.code);   // Shows the physical key

});



**Example: Input field capturing**

<input type="text" id="inputBox" placeholder="Type something">

<script>

let input = document.getElementById("inputBox");

input.addEventListener("keyup", function(e) {

&nbsp;   console.log("You typed:", e.key);

});

</script>



**2. Mouse Events**

Common mouse events:

i)click – mouse click

ii)dblclick – double click

iii)mousedown – mouse button pressed

iv)mouseup – mouse button released

v)mousemove – moving the mouse

vi)mouseenter / mouseleave – hovering



**Example: Mouse click event**

let btn = document.getElementById("myButton");

btn.addEventListener("click", function(e) {

&nbsp;   console.log("Button clicked!");

&nbsp;   console.log("Mouse X:", e.clientX); // X coordinate

&nbsp;   console.log("Mouse Y:", e.clientY); // Y coordinate

});



**Example: Mouse hover**

let box = document.getElementById("hoverBox");

box.addEventListener("mouseenter", function() {

&nbsp;   box.style.backgroundColor = "yellow";

});

box.addEventListener("mouseleave", function() {

&nbsp;   box.style.backgroundColor = "lightblue";

});



**3. Event Object Properties**

Property	Description

event.key	Key pressed (keyboard)

event.code	Physical key code (keyboard)

event.clientX	X coordinate of mouse in viewport

event.clientY	Y coordinate of mouse in viewport

event.target	Element where the event occurred

event.type	Type of the event (click, keydown)

event.preventDefault()	Prevents default action (like submitting a form)



**Example: Keyboard + Mouse**

document.addEventListener("keydown", function(e) {

&nbsp;   console.log("Key pressed:", e.key);

});



document.addEventListener("click", function(e) {

&nbsp;   console.log("Mouse clicked at:", e.clientX, e.clientY);

});



**4. Interactive HTML Example**

<button id="myButton">Click Me!</button>

<div id="hoverBox" style="width:100px;height:100px;background:lightblue;margin-top:10px;">Hover me</div>

<input type="text" id="inputBox" placeholder="Type here">



<script>

let btn = document.getElementById("myButton");

btn.addEventListener("click", e => {

&nbsp;   console.log("Button clicked! X:", e.clientX, "Y:", e.clientY);

});



let box = document.getElementById("hoverBox");

box.addEventListener("mouseenter", () => box.style.backgroundColor = "yellow");

box.addEventListener("mouseleave", () => box.style.backgroundColor = "lightblue");



let input = document.getElementById("inputBox");

input.addEventListener("keydown", e => {

&nbsp;   console.log("Key pressed:", e.key, "Code:", e.code);

});

</script>





###### 5)Explore npm and npx

Answer-

***What is npm?***

npm (Node Package Manager) is a tool that comes with Node.js. It is used to:

i)Install packages/libraries for Node.js and JavaScript projects.

ii)Manage dependencies for your project.

iii)Run scripts defined in package.json.

**Common npm commands:**

i) Check npm version

npm -v

ii) Initialize a new project

npm init -y   # creates package.json

iii) Install a package locally

npm install lodash

iv) Install a package globally

npm install -g nodemon

v) Check installed packages

npm list



***What is npx?***

npx is a package runner that also comes with npm (since npm v5.2+). It is used to execute packages without installing them globally.



***Why use npx?***

1.Run CLI tools directly.

2.Avoid global installation clutter.

3.Use the latest version of a package.



**Common npx examples:**

**1. Create a React App**

npx create-react-app my-app



>Creates a new React project called my-app.

>No need to install create-react-app globally.



**2. Run eslint on a project**

npx eslint index.js



>Runs eslint linter without installing it globally.

>Checks index.js for code style and errors.

