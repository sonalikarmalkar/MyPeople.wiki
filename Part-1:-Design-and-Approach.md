## Design ad Approach

When I first began working on this assignment, I immediately started on the design display of the web application. Being more experienced in frontend display, it was easier to figure out the flow of the application in terms of the actual layout, so I started there. After creating a few different wireframes and flow charts, I decided on having a one-page application in which you can add a person, delete a person, and view the people you have added all in one frame. The table is also sortable by name.

I chose to complete this project in Angular CLI because I found it easiest to develop the frontend and also learn how to develop the backend in this framework. I recognized that the operations of the application could be implemented with CRUD requests, so I had to learn how to use a web API in Angular as well. I utilized the Angular documentation (1) to better understand this and develop it into the application.

Given that my backend experience is limited, initially, I was not sure what the best approach would have been to store the objects. I referred to the Angular documentation (1) on this part as well, and used the suggested method of storing objects in memory. Similarly, I had to learn how to test in Angular, and referred to resources (2) and (3), as well as some Stack Overflow questions (4).

Although it is never the case in the real world, for simplicity, I made the assumption that the user is a perfect user. I also made the assumption that the table would only be sorted by name. 

## Resources

(1)[Angular Documentation](https://angular.io/docs)

Used to understand HTTP requests for API calls between frontend and backend, as well as for implemented data storage in memory.

(2)[Angular Testing Documentation and Guide](https://angular.io/guide/testing)

Used to understand testing in Angular.

(3) [Angular Testing](https://codecraft.tv/courses/angular/unit-testing/angular-test-bed/)

(4) [Angular Testing - Stack Overflow](https://stackoverflow.com/questions/37990993/property-subscribe-does-not-exist-on-type-void-angular-2-asp-net-core)

Used as a guide to write spec tests in Angular.