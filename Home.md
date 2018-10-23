# Welcome to the HomeFit wiki!
* ## JavaScript
* pros and cons of JavaScript vs. other languages
* event loop
* scope / closures
* loops
* hoisting
* instantiation patterns
* truthy and falsy
* type coercion
* objects
* prototypes
* this
* bind / currying
* Best practices
* Short-circuiting
* Switch / case
* Ternary operator
* Variables in for loops
* Recursion call stacks
* Namespacing
* ES6
* let vs const vs var
* arrow functions
* promises
* generators
* iterators
* for-of vs. for-in loop
* classes
* destructuring
* string interpolation
* modules
* transpiling
* Lesser-known
* Maps / Sets
* Proxies
* Reflections
* Augmented methods
* Math
* Number
* Array
* Object (especially Object.assign)
* Strings and Unicode
* ### HTTP
* HTTP requests and responses
* HTTP headers
* HTTP response codes
* HTTP basic auth
* What is a cookie?
* AJAX / JSONP
* ReST (and how it compares to SOAP, Graph, etc.)
* Asynchronous ReST
* ## Databases
* What does "ACID compliant" mean?
 1. Atomicity - Each command/query is a unique unit
 2. Consistency - Transactions happen in full
 3. Isolation - Each transaction is seperate
 4. Durable - Database will persist in the failure of a transaction
* Database transactions
 A unit of work performed within a database management system
* Migrations
  Data migration is the process of making a copy of data and moving it from one device or system to another, preferably without disrupting or disabling active business processing. After data is transferred, processing uses the new device or system.
* ORMs
  Rather than being oriented in tables with schema formatting, data can be related to objects with similar properties.  
 MongoDB is an effective ORM
* SQL databases
  SQL (Structured Query Language) is a standardized programming language used for managing relational databases and 
 performing various operations on the data in them.

*** Popular SQL databases and their differences**
* PostgreSQL
  PostgreSQL uses tables, constraints, triggers, roles, stored procedures and views as the core components that you work with. A table consists of rows, and each row contains a same set of columns. PostgreSQL uses primary keys to uniquely identify each row (a.k.a. record) in a table, and foreign keys to assure the referential integrity between two related tables.
* MySQL
  MySQL is an open-source relational database management system (RDBMS). Just like PostgreSQL, and all other relational databases for that matter, MySQL uses tables as a core component and has more-less the same feature set as PostgreSQL.
* Oracle
  The best performing DBMS.
  Oracle’s revolutionary cloud database is self-driving, self-securing, self-repairing, and designed to eliminate error- 
 prone manual data management. 
* SQLite
 A DBMS that is embedded in the end program.  Extremely light

* what is a "relational" database
 a database structured to recognize relations among stored items of information
* what's a B-Tree, and why does it matter for a database?
  a self-balancing tree data structure that maintains sorted data and allows searches, sequential access, insertions, and 
 deletions in logarithmic time.
 * keeps keys in sorted order for sequential traversing
 * uses a hierarchical index to minimize the number of disk reads
 * uses partially full blocks to speed insertions and deletions
 * keeps the index balanced with a recursive algorithm
* Primary key vs foreign key
 Primary Key - a key in a relational database that is unique for each record. 
 Foreign Key - defined in a second table, but it refers to the primary key or a unique key in the first table.

*** Schema design**
* normalization
 the process of reducing the duplication of the data. It is using join tables instead of replicating data
* denormalization
  we decide that we’re okay with some redundancy and some extra effort to update the database in order to get the efficiency advantages of fewer joins.

* Basic select statements
 Simple DB query that gets an item FROM the specified table
* Joins

* Sub-selects

* Grouping

* NoSQL databases
* MongoDB
* why is Mongo useful, why it might suck
* what's a "document database"? how does it work?
* aggregation pipeline
* Mongo indexing
* BSON
* Memcache
* Redis
* Serialized / Queued / Atomic transactions
* why is Redis useful, why it might suck
* the most-useful Redis data types
* the most-useful Redis operations
* CouchDB
* MapReduce
* LevelDB
* Cassandra
* Riak
* Neo4j
* HDFS / HBase with Hadoop
* ### Browsers
* What is the DOM?
* How would you design the DOM, if you had to make it from scratch?
* Outline how browsers keep your data secure
* What is a virtual DOM?
* What happens when you load a page?
* Async vs. Defer
* Pagination and eager loading
* Event handling and bubbling
* Event delegation
* ### Regular expressions
* ### Automation
* Grunt / Gulp
* ### HTML
* semantic markup is in reference to how HTML tags work. Each tag does a specific task to the contents within it whether it is an h1 tag or a p tag.
* Responsive & Adaptive design: responsive design provides an optimal viewing experience by resizing to maintain the same experience regardless of screen size. adaptive design is where instead of one layout that changes there are multiple layouts that are each designed for different devices and sizes.
* block vs inline: a block element always starts on a new line and takes up the full-width available whereas inline does not take up a new line and only take ups as much space as needed
* Client-side vs. server-side rendering. Client-side rendering is where you handle a good portion of the logic of your site in the client whereas server-side rendering is where nearly all if not all the logic is handled in the server. There are pros and cons to both and the choice to use either is highly dependent on what your application is attempting to offer and achieve.
* templating is often good for quickly setting up some scaffolding in a short amount of time which can be good for rapid prototyping.
* popular JS template engines: mustache, underscore, EJS, handlebar.js, jade templating
* interpolation is often used to take a template and interpret it into HTML for the browser
* control flow is the order in which a computer executes statements, this is typically done for the first line to the last line.
* how is HTML rendered by the browser? the browser will create a dom tree as well as a CSS tree and combine those into what is known as the render tree or renderer. the renderer knows where to put its children and how they need to look based on the information of the two trees used to create it.
* what is "reflow"? is the web browser process for recalculating the geometry and placement of the elements on the page
* accessibility is often referring to either the interface options that allow those who may not be able to interface with the application normally ie a text-speech reader for those who have impaired vision
* ### CSS
* what does "cascading" mean? cascading means that styles can fall or cascade from one style sheet to another, allowing multiple sheets to be used on the same HTML document
* how do you organize your stylesheets, and why? ideally, you want to organize it for the best readability. Generally organized from top to bottom. Frameworks are also really handy for providing a well-understood structure.
* selectors define the elements to apply the CSS rules to.
* native JS selectors are methods that allow for selecting different elements such as document.querySelector()
* jQuery selectors are selectors from the jQuery library. They allow for easier access to the different elements of the dom and allow for manipulation from a javascript file or script tag
* computing specificity. the four main pillars inline styles, IDs, classes, attributes, and elements. the latest specificity tends to override the others.
* pseudo-classes is a keyword added to the end of a selector and prompted by a ":" symbol.
* box model is a model for describing the layout of HTML and CSS. usually including the margin than the border, then the padding than the content
* how does CSS help to make a responsive web app? CSS can be used to make adjustments based on a percentage scale which can help keep ratios when the screen size changes
* CSS libraries animate.css, font awesome, ionic, hover.css, normalize.css,  
* Bootstrap is a CSS framework that is used fairly widespread for the fact that Bootstrap is mobile first in design which allows for really clean resizing and mobile-friendly UI
* Material-UI uses JSS which is basically CSS written in javascript. It was also created with React in mind.
* Normalize.css and ResetCSS are both used to make CSS for each browser look the same for an application. reset removes all the browser built in css and normalize removes most but keeps some defaults
* ## Tools and Frameworks
* ### Server
* Node
* what is a server? a server is a computer that handles requests sent from the client. A server is also the code and logic written for an application that usually runs on the previously stated server.
* what is Node? a javascript runtime environment. both the browser and node run on the v8 javascript runtime engine. it will also break down the javascript into machine code to allow for faster runtime
* Streams are collections of data that might not be available all at once and do not take up a specific amount of space.
* How does Node compare to other server-side technologies? there are many arguments for and against node, there are some developers who still have a strong fondness for PHP, but Node has a growing code base and showing to be a good hot ticket item right now.
* why Node is useful, why it might suck. Node is useful for many reasons, but one of them is the interaction with JSON being more streamlined. It can be more verbose than other serverside options such as PHP and Hack
* Useful packages ask-sdk, actions-on-google, pg-promise, express, body-parser, hapi, nodemon, jest, chai, mocha
* Node-inspector is a debugger interface for node.js that uses blink developer tools.
* Nodemon is a development tool that allows you to run your server language and make changes to it that automatically update without having to flip the server off/on
* Express vs. HAPI, Koa, and others. Koa fully embraces ES6, but is somewhat unstable and heavily being developed. hapi is designed with configuration over code, and is designed with bigger applications in mind, but with that, it can be a bit much for smaller applications. Express has the largest community backing it, but there can be some issues with somethings that have to be done manually that are handled in the other two such as errors.
* Middleware is the part of your software that links the client to the backends logic just before your route handlers
* Router the part of the back that handles the endpoints and responds with the appropriate response
* ### Client
* jQuery
* D3
* React
* what is React?
* compare React vs Angular
* Flux / Redux
* React Native
* JSX
* Angular
* What Is Angular?
* Ionic
* compare React vs Angular
* Angular 1.x vs Angular 2
* Typescript
* Backbone
* what is Backbone?
* why Backbone is useful, why it might suck
* Ember
* what is Ember?
* why Ember is useful, why it might suck
* ### Code management
* git
* git basics
* git gotchas
* why do people refer to "the SHA-1"?
* merge vs rebase debate. where do you stand?
* GitHub
* ### Package management
* apt-get
* brew
* npm
* ### Dependency management
* Webpack
* Browserify
* nvm
* ### Deployment
* AWS
* Digital Ocean
* Heroku
* ## Concepts
* ### Problem-solving
* problem decomposition
* Case-based reasoning
* Back-of-the-envelope
* "examplify"
* pattern-matching
* simplify then generalize
* Base case, then inductive reasoning
* How to apply scientific method to programming?
* ### Programming paradigms
* imperative vs. declarative
* object-oriented
* functional programming
* functors / monads
* higher-order functions
* lambda expressions
* Reactive programming
* recursion
* dynamic programming / memoization
* Limiting the call stack
* ### System design
* Client-server
* Workers
* Service-oriented architecture
* Multi-tier architecture
* MVC
* MV* (pronounced "MV-star")
* asynchronous programming
* callback hell
* multi-threading
* race condition
* Pub/sub
* Middleware
* ReST
* HTTP "verbs"
* CRUD
* what should you consider when you design an API?
* DRY (related to "single source of truth")
* single-responsibility principle
* idempotency
* loose coupling / separation of concerns
* cohesion versus coupling
* statelessness
* "shared-nothing" architecture
* abstraction
* contracts (interfaces) between components
* modules
* classes
* duck typing
* data-hiding
* interface versus implementation
* ### Networking
* TCP/IP
* TCP vs. UDP
* ports
* socket
* WebRTC
* DNS
* HTTP
* HTTPS
* hostnames
* domains and subdomains
* how email works
* proxy
* reverse proxy
* load balancer
* MIME types
* URI
* CDN
* DDOS
* standards/RFC's
* what really happens when you upload a file?
* ### Operationalizing / Productionizing your system
* Scaling
* vertical scaling
* horizontal scaling
* sharding
* caching
* Database replication
* Monitoring
* Configuration management
* Branch management
* Release management
* ### Project management
* Agile vs waterfall
* MVP
* ### Testing and writing testable code
* Try / Catch
* Debugging with Chrome Dev Tools
* Black-box vs white-box
* Regression testing
* Unit testing vs integration testing
* Smoke-testing vs end-to-end testing
* Testing libraries
* selenium
* mocha, chai, etc
* can you use these on the fly? no harness or setup provided...
* Continuous integration
* online CI services
* Jenkins
* Mocking & Stubbing
* How testing improves system design
* ### Security
* Hashing vs encryption
* Authentication vs authorization
* Common encryption ciphers
* Public-Private Key Encryption
* oAuth
* Same-origin policy
* XSS
* CORS
* ### Data structures
* Linked lists
* Strings
* Arrays
* Trees
* Binary search tree
* Trie
* Heap
* Stacks
* Queues
* FIFO vs LIFO
* Dequeue
* Graphs
* Hash tables
* ### Algorithms
* Big-O
* Search
* Sort
* Bubble sort
* Merge sort
* Insertion sort
* Quick sort
* Radix sort
* Time and Space Complexity (Big O notation)
* ### How computers work
* Memory
* Speed of different data storage options
* What does the OS really do when your program instantiates an object?
* Memory management
* What does "swapping to disk" mean? Why would you care?
* Garbage collecting
* Index / Search
* Binary stuff
* Bit-twiddling
* What are "floating point errors"?
* Code interpretation and compilation
* Call stacks
* What is a stack overflow?
* common unix command line utilities
* How does the internet work
* What is the 'full stack'?