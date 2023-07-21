# Platform Architecture: 
## Frontend:
* [Node.js](https://nodejs.org/en)
* [Vite](https://vitejs.dev/)
* [React](https://react.dev/)
* [TypeScript](https://devdocs.io/typescript/) 
* [emotion.js](https://emotion.sh/docs/introduction)
* [leaflet.js](https://leafletjs.com/) + [react-leaflet](https://react-leaflet.js.org/)
* [Cypress](https://www.cypress.io/)
***
### Node.js
| Pros | Cons| Documentation Links|
|--------|----------|-----------------|
| + Highly performant and scalable <br> + Utilizes caching to boost time <br> + Large community support <br> + Cost-effective <br> + Uses JS/TS | - Unstable API <br> - Lack of Library Support <br> - Async Programming Model (Single threaded) <br> - Performance can be reduced with heavy tasks (single threaded) <br> - Callback hell |https://nodejs.org/en/docs   |

#### Alternative Solution
None. We knew we wanted to build a React TypeScript application from the beginning, node.js aligns with that solution, and also the allows us to code front-end and back-end in a single language.

#### Reasoning:
The entire development team is well-acquainted with node, and that familiarity allowed us to make haste in development. In addition, the large community, the ability to use the same language for both front-end and back-end, and the cost (free) make it the best choice for us.


***
### Vite

Sure, here's the table in Markdown format with the requested columns:

| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + esbuild bundler is faster than Webpack used by Create-react-app <br> + Hot reload is faster (like 1/10th) <br> + plugin support developed with rollup.js in mind <br> + Server Side Rendering Support <br> + Has a PWA Plugin | - Smaller community pool since its a newer tool <br> - Harder to find support or solutions during development <br> - Limited browser support (Uses Modern ES6 Javascript features) <br> - We haven’t used this, might have a slight learning curve | https://vitejs.dev/ <br> https://vite-pwa-org.netlify.app/ |

#### Alternative Solution
[Create-React-App](https://create-react-app.dev/docs/getting-started) was our primary alternative, as the team had some familiarity with using it before. However, Vite was suggested to us by our sponsor, and once we investigated it further we found it offered us more advantages than disadvantages. 
#### Reasoning: 
Offers significantly faster build time than create-react-app + faster hot-reloading, which allowed for faster development iteration. It's framework-agnostic, and also has a plugin to assist in PWA development(VitePWA), which assisted our development speed.
***

### React

| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Javascript/Typescript is a broadly used and adopted language <br> + Uses JSX to blend in HTML elements making easily digestible components <br> + Nearly 12 million sites use React <br> + Large userbase / documentation for support resources and tutorials <br> + High-performance language <br> + Faster reload times using virtual DOM | - Framework is not fully featured <br> - SEO Handling is bad due to nature of use <br> - Official Documentation is poor <br> - Non-fixed structure <br> | https://react.dev/ |


#### Alternative Solution
None. Using React was a requirement for the application.

#### Reasoning
The team is required to use React, but even if that was not the case, the team is very familiar with React development and would have likely enacted a React-based solution of our own accord.

***

### TypeScript
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Turns Javascript from a loosely typed language to a strongly typed one <br> + Compiles into plain old Javascript <br> + Enforces Type compliance <br> + Compatible with Node <br> + Less bugs introduced than using vanilla JS thanks to type enforcement <br> + Full stack language <br> | - Higher level of complexity <br> - Another layer added on top of JS Development <br> - Least environmentally friendly language (fact) | https://www.typescriptlang.org/docs/ |


#### Alternative Solution
JavaScript. We declined to use JavaScript because of its loosely-typed nature, hoping to preemptively avoid code conflicts/collisions.
#### Reasoning: 
We chose to use TypeScript due to the ambiguous nature of vanilla JavaScript. As this project involves multiple members, we thought it prudent to leverage TypeScript's "strongly-typed" nature to enforce consistency in our code. There was a slight learning curve, but it has made up for that by fostering a more consistent development environment.

***

### Emotion.js
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Framework agnostic or for use with React <br> + Supports the styled.div style API <br> + Supports all popular browsers and IE 11 <br> Easy to use <br> + Locally scoped styles, components become more modular <br> + Break away from classes and ids | - Runtime overhead <br> - Increases bundle size (not particularly huge but adds up with scale) <br> - Clutters React DevTools <br> - Continually adding CSS rules during each rerender | https://emotion.sh/docs/introduction |

#### Alternative Solution
[styled-components](https://styled-components.com/). emotion.js functions much the same as styled-components, but with a few tweaks for easier development.
#### Reasoning
We chose emotion.js as our styling library primarily because team already has experience using styled-components, and emotion functions much the same. This familiarity allowed us to decrease our iteration time, while not adding much complexity.
***

### Leaflet.js + react-leaflet
[Separate Decision Log Here](https://github.com/bcgov/citz-imb-wayfinder/wiki/Mapping-Decision-Log).
***

### Front-end Testing: Cypress
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Simple and easy-to-use API for writing tests <br> + Built-in support for real-time reloads and debugging <br> + Extensive documentation, active community <br> + Supports modern JavaScript frameworks like React, Vue.js, and Angular <br> + Built-in support for end-to-end testing and integration testing | - Requires a separate setup to handle testing of server-side code (API testing) <br> - May require additional effort to configure for projects with complex authentication mechanisms  <br> - Newer framework, may lack some features found in more established testing tools | https://docs.cypress.io/guides/overview/why-cypress |

#### Alternative Solution
[Selenium](https://www.selenium.dev/). We initially considered Selenium, but upon further investigation we realized while the intial suite is free, more involved testing and reporting could cost money.
#### Reasoning
Cypress is already used within IMB, so we elected to use a library wherein we would be able to find local support for development issues. It's also free.


***
## Backend: 
* [Node.js](https://nodejs.org/en)
* [Express.js](https://expressjs.com/)
* [TypeScript](https://devdocs.io/typescript/)
* [Mongoose](https://mongoosejs.com/docs/)
* [Jest](https://jestjs.io/)
***
### Node.js
[See above.](#nodejs)
***
### Express.js
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + It’s free, no cost of overhead <br> + It uses Javascript/Typescript which is a well-known and adopted language <br> + Very configurable and customizable <br> + Large variety of middleware <br> + Minimalist | - Potential for vulnerabilities <br> - No out of box safety measures <br> - Package dependencies <br> - Code organization is developer dependent <br> - Event-driven nature (callback hell) | https://expressjs.com/en/4x/api.html |


#### Alternative Solution
[Nest.js](https://docs.nestjs.com/). Nest is built on-top of express.js and is natively built with TypeScript, which made it a promising candidate. However as we learned more about how to integrate it, we found it added complexity.
#### Reasoning
Ultimately, we went with express.js due to ease-of-use and familiarity. 
***
### TypeScript
[See above.](#typescript)
***
### Mongoose
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Provides built-in validation for data types, required fields, and other validation constraints <br> + Allows defining a schema for MongoDB collections <br> + Provides middleware hooks for pre and post-processing of data <br> + Provides a fluent API for building queries <br> + Supports population, which reduces the number of database queries required to retrieve the data | - Steep learning curve (mainly if not familiar with MongoDB) <br> - Added performance overhead can impact scalability in high traffic scenarios <br> - More memory required to store schemas and metadata <br> - Schemas can be limiting if the data model is constantly changing <br> - Being an abstraction layer on top of MongoDB, it can be hard to fully utilize all of MongoDB’s advanced features | https://mongoosejs.com/docs/ |

#### Alternative Solution
[MongoDB Node.js Driver](https://www.mongodb.com/docs/drivers/node/current/). This is the default node.js driver for mongoDB. Better performance than mongoose, but more requires more "involved" schema validation.
#### Reasoning
Schema validation was more readibly intregable with mongoose and the performance overhead was negligable, so that was the library we chose.
***
### Back-end Testing: Jest
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Easy to set up and get started with minimal configuration <br> + Supports a wide range of testing types: unit, integration, and snapshot testing <br> + Provides built-in code coverage reporting <br> + Fast and parallel test execution, improving test suite performance  <br> + Integrates well with modern JavaScript frameworks and libraries <br> + Actively maintained by a large community and Facebook (the original creator) <br> + Integrates seamlessly with other tools like Babel and webpack | - Primarily designed for unit testing, not as suited for end-to-end or browser testing <br> - Can be less suitable for testing applications with complex asynchronous code <br> - Some features may require additional configuration or plugins <br> - Limited cross-browser testing support (mainly focused on Node.js environment) <br> - Some developers may find the assertion style less intuitive compared to other testing frameworks | https://jestjs.io/docs/getting-started |


#### Alternative Solution
[Mocha](https://mochajs.org/). 
#### Reasoning
Jest is free, and is already used within IMB. We elected to choose the technology with a larger community.

***

## Database:
* [MongoDB](https://www.mongodb.com/docs/) 

### MongoDB
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + Mongoose integrates MongoDB with Express.js easily <br> + Non-relational <br> + We don’t need ACID compliance <br> + Schema-less <br> + No keys <br> + No table management <br> + Good for pooling data <br> + Fast Queries | - Security <br> - Consistency-check limitations <br> - Less mature (less online resources) <br> - Doesn’t self scale <br> - Lacks triggers putting more work on API <br> - Requires more storage | https://www.mongodb.com/docs/ |


#### Alternative Solution
None. MongoDB was perfect for our solution, and the team is well-acquainted with its usage, fostering development speed
#### Reasoning 
Primarily chosen due to familiarity with the MERN stack as a whole, and the fact that our use case doesn't necessitate relational/structured data storage.
***
## Data Visualization:
* [PowerBI](https://learn.microsoft.com/en-us/power-bi/)

### PowerBI
| Pros | Cons | Documentation Links |
|------|------|--------------------|
| + User-friendly interface <br> + Interactive visualizations <br> + Real-time and scheduled refresh <br> + Integration with Microsoft ecosystem <br> + Easier collaboration and sharing | - 10GB limit per dataset using free version <br> - Advanced features require pro version <br> - Customization limitations | https://learn.microsoft.com/en-us/power-bi/ |



#### Alternative Solution
[D3](https://d3js.org/). This is an open-source library for creating interactive data visualizations. It is very powerful and offers very granular control, but requires a large time investment to write the relevant code.
#### Reasoning
All we had to do to integrate PowerBI was link it to our endpoints, specify the data to report, how we wanted it visualized, and PowerBI created the relevant visualizations. The incredible ease-of-use combined with our time constraints made PowerBI the easy choice. 
