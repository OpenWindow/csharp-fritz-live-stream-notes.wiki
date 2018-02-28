
***
# [Feb 27th 2018 - Project Refactoring with Steve Smith](https://www.youtube.com/watch?v=LXH1gz8utZA)
Guest Introduction: Steve Smith 
* Twitter - [@ardalis](https://twitter.com/ardalis)
* Blog - [www.ardalis.com](https://ardalis.com/)
* Podcast - [Weekly Dev Tips](http://www.weeklydevtips.com/)

Jeff talks about what the project is about and works on refactoring the project along with Steve (parallel programing via VS Live Share)

 1. Code within controller should be very thin. Its responsibility is receive input and send request to X (a service) and return View. Move the code to either a service and use dependency inject the service into controller or use static helper method if it is static code.
> It is important to focus on one thing when refactoring the code - SS
2. [~00:20:00] Models Vs ViewModels: ViewModels are DTOs for your View and Controller. In API projects it is usually called ApiModel. ViewModels only contain properties and may be some model validation - No Methods.
3. [~00:20:15] Single responsibility principle: 
4. [~00:27:00] comment - Anemic domain model
5. [~00:43:00] - comment: When to use AutoMapper for mapping model to ViewModel? Ans: For smaller projects, do by hand and replace with AutoMapper later.
6. ViewBag is smelly. Recommendation is to use ViewModel. That helps to catch bugs early.


# Tools mentioned
* posh-git
* [gitkraken](https://www.gitkraken.com/)
* Visual Studio git plugin
