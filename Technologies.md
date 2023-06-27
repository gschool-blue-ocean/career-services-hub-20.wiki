# Welcome to the career-services-hub-20 wiki!

Below are the technologies used within our project with links to their respective documentation.

## PostgreSQL
Link to documentation: https://www.postgresql.org/docs/
### Use: 
An open-source relational database management system (RDBMS) known for its robustness, reliability, and advanced features. Its purpose is to store, manage, and retrieve structured data efficiently. PostgreSQL supports ACID (Atomicity, Consistency, Isolation, Durability) transactions, ensuring data integrity. It offers a wide range of datatypes, advanced indexing options, and powerful query capabilities, including support for complex SQL queries and joins. PostgreSQL is widely used in various applications, ranging from small projects to enterprise-level systems, for data storage, data analysis, and web application development. Its extensibility, scalability, and community support make it a popular choice for reliable and scalable data management.

## Express.js
Link to documentation: https://expressjs.com/
### Use: 
A minimalist and flexible web application framework for Node.js. Its purpose is to simplify the creation of web applications and APIs by providing a robust set of features and a clean, intuitive API. Express.js handles routing, middleware management, and request/response handling, making it easy to build server-side logic. It offers a wide range of extensions and middleware modules for additional functionality. Express.js is commonly used for creating RESTful APIs, single-page applications, and server-side rendering. Its simplicity, scalability, and large community support make it one of the most popular frameworks for building web applications with Node.js.


## React
Link to documentation: https://react.dev/
### Use:
A JavaScript library for building user interfaces. Its purpose is to provide a declarative and efficient way to create interactive UI components that update efficiently based on changes in data. React follows a component-based architecture, allowing developers to break the user interface into reusable and encapsulated components. It utilizes a virtual DOM to efficiently update only the necessary parts of the UI. React is widely used in web development to create dynamic and responsive applications. It provides a robust ecosystem of tools, libraries, and community support, making it a popular choice for building modern user interfaces.


## Node.js
Link to documentation: https://nodejs.org/en/docs
### Use:
A JavaScript runtime built on Chrome's V8 JavaScript engine. Its purpose is to enable server-side development using JavaScript, allowing developers to build scalable and efficient web applications. Node.js provides an event-driven, non-blocking I/O model, which makes it lightweight and highly performant. It has a rich ecosystem of modules and libraries, empowering developers to build various types of applications, such as web servers, APIs, real-time applications, and command-line tools. Node.js's use cases include back-end development, microservices architecture, streaming applications, and serverless functions. Its versatility, speed, and extensive package manager (npm) make it popular among developers for server-side JavaScript development.


## Vite
Link to documentation: https://vitejs.dev/
### Use: 
A high-performance blockchain platform designed to facilitate efficient and scalable decentralized applications (dApps). Its purpose is to address the limitations of traditional blockchain networks by utilizing a unique asynchronous architecture and a directed acyclic graph (DAG) data structure. Vite aims to provide fast transaction processing, low fees, and seamless scalability for developers and users. It offers a range of tools, APIs, and smart contract capabilities to enable the creation of secure and user-friendly dApps across various industries. Vite's focus on performance and scalability makes it suitable for applications that require high throughput and real-time interactions.

## Vitest
Link to documentation: https://vitest.dev/
### Use: 
A unit testing framework powered by Vite. It has many modern features such as out of the box typescript and JSX support, component testing for Vue, React, Svelte, Lit and more.

## Prettier
Link to documentation: https://prettier.io/
### Use: 
Tool used to automatically format code across various programming languages. Its purpose is to enforce consistent code styling and improve code readability by applying a standardized formatting style. Developers can integrate Prettier.io into their projects to automatically format code according to predefined rules, reducing the need for manual formatting. Prettier.io supports a wide range of programming languages and offers customizable configuration options to align with specific code style guidelines. Its use helps maintain a clean and consistent codebase, enhances collaboration among developers, and saves time by automating the formatting process.

## React-Testing-Library
Link to documentation: https://testing-library.com/docs/react-testing-library/api/
### Use:
A testing utility for React applications that focuses on testing user interactions and behavior rather than implementation details. Its purpose is to provide a simple and intuitive way to write tests that closely resemble how users interact with the application. By simulating user actions and examining the resulting changes in the UI, React Testing Library helps ensure that components and features function as expected from a user's perspective. It encourages writing tests that are resilient to implementation changes, making them more maintainable. React Testing Library is widely used in the React ecosystem for unit and integration testing of React components.

## MSW
Link to documentation: https://mswjs.io/
### Use: 
A library that helps simulate and intercept API requests in a browser environment during development and testing. Its purpose is to decouple frontend development from backend dependencies by providing a way to mock API responses and simulate various scenarios without making actual network requests. With MSW, developers can define mock handlers that intercept requests and return custom responses, allowing them to test different states, error scenarios, and edge cases. It enables faster and more reliable testing, reduces dependencies on live APIs, and promotes isolated development and testing of frontend applications.

## Supertest
Link to documentation: https://github.com/ladjs/supertest
### Use: 
A JavaScript library designed for testing HTTP servers, particularly with Node.js. Its purpose is to provide a high-level abstraction for making HTTP requests and asserting the responses received. Developers use Supertest to write test cases for their server APIs, enabling them to simulate HTTP requests and verify the expected behavior of their endpoints. It simplifies the process of making requests, handling cookies, and asserting the responses by providing a clean and intuitive API. Supertest integrates well with popular testing frameworks like Mocha or Jest, making it a powerful tool for testing and validating the functionality of server-side code.

## Docker
Link to documentation: https://www.docker.com/
### Use: 
Docker is a platform that enables the creation, deployment, and management of lightweight and isolated containers. Its purpose is to simplify the packaging and distribution of applications, along with their dependencies, into portable and self-contained units called containers. Docker allows developers to package their application and its dependencies as a single unit, ensuring consistent behavior across different environments. Containers created with Docker are lightweight, fast to start and stop, and can run consistently on any platform that supports Docker. Docker is widely used for application deployment, microservices architecture, continuous integration/continuous deployment (CI/CD), and facilitating development and testing workflows.

## Jest
Link to documentation: https://jestjs.io/
### Use: 
A popular JavaScript testing framework primarily used for unit testing JavaScript applications, including those built with frameworks like React, Vue, and Angular. Its purpose is to provide a simple and powerful tool for writing tests, running test suites, and generating detailed test reports. Jest offers an intuitive API, built-in mocking capabilities, and features like snapshot testing and code coverage analysis. It encourages developers to write test cases that are isolated, reliable, and easy to understand. With its fast execution and comprehensive functionality, Jest has become a preferred choice for JavaScript developers to ensure the quality and stability of their codebase through automated testing.

## JSON Web Token
Link to documentation: https://jwt.io/
### Use: 
A compact and self-contained token format used for secure communication and authentication between parties. Its purpose is to transmit information securely as a digitally signed and encrypted token. JWTs are commonly used in web applications and APIs to authenticate and authorize users by securely storing and verifying their identity and permissions. JWTs consist of three parts: a header, a payload, and a signature. They can carry various types of data, such as user claims or session information, and can be easily decoded and validated by servers. JWTs provide a stateless and scalable approach to authentication and authorization in distributed systems.

## Bcrypt
Link to documentation: https://www.npmjs.com/package/bcrypt
### Use: 
A popular cryptographic hashing function designed to securely store passwords and sensitive data. Its purpose is to provide a one-way hashing mechanism that is resistant to brute-force attacks. Bcrypt uses a salted hashing technique, which adds a unique random value to each password before hashing, making it harder to crack with precomputed hash tables or rainbow tables. Bcrypt's slow hashing algorithm makes it computationally expensive, further strengthening its resistance against brute-force attacks. It is commonly used in applications and systems to store and verify user passwords securely, ensuring that even if the hashed passwords are compromised, they are difficult to reverse-engineer.

## Socket.io
Link to documentation: https://socket.io/
### Use: 
A JavaScript library that enables real-time, bidirectional communication between web clients and servers. Its purpose is to provide a seamless and reliable connection that allows instant data transfer and event-driven communication. Socket.IO abstracts the underlying transport protocols, such as WebSocket, AJAX long polling, or server-sent events, and provides a unified API for developers. It is commonly used for building real-time applications, chat systems, collaborative tools, and live dashboards. Socket.IO simplifies the process of handling real-time data synchronization and enables interactive and responsive web experiences by facilitating efficient and continuous communication between the server and clients.



