# CS-230-Module-8
SNHU CS230 Software Design Document for The Gaming Room

Briefly summarize The Gaming Room client and their software requirements. Who was the client? What did they want you to design?
The Gaming Room is a client that wanted to expand their existing Android game, Draw It or Lose It, into a web-based platform accessible from any device with a browser. The game is modeled after the TV show Win, Lose or Draw, where teams race to guess what a player is drawing before time runs out. The software needed to support multiple teams and players per game, enforce unique game and team names, run as a single game instance in memory at a time using the Singleton pattern, and be built in Java for a distributed web environment.

What did you do particularly well in developing this documentation?
The Evaluation section was handled particularly well. The comparison table across Mac, Linux, Windows, and Mobile for server side, client side, and development tools gave a clear, organized breakdown that made it easy to see the trade-offs at a glance. The Recommendations section also tied those findings back to concrete, justified technology choices, making the reasoning easy for both the client and developers to follow.

What about the process of working through a design document did you find helpful when developing the code?
Writing out the requirements and domain model before touching any code forced a clear picture of how the classes needed to relate to each other. Defining things like the Singleton pattern for GameService and the composition relationships between Game, Team, and Player early on meant those design decisions were made intentionally rather than stumbled into. It essentially served as a blueprint that reduced guesswork during implementation.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?
The System Architecture View section would be the top candidate to revise. It was left as a placeholder note rather than actual content. A proper revision would include a real architectural diagram showing the three-tier layout (presentation, application, and data layers) and how the client browser, Spring Boot backend, and MySQL database communicate with each other. That visual would make the document significantly more useful for the development team.

How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?
The user's core need was accessibility, they wanted the game playable across any device without downloads or installs. That directly shaped the recommendation for a web-based front end using HTML, CSS, and JavaScript, rather than building native apps for each platform. Considering user needs matters because a technically sound system that's hard to use or inaccessible to part of your audience isn't actually solving the problem. Design decisions made without the user in mind tend to create friction that drives people away from the product entirely.

How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar application?
The approach centered on identifying patterns early, specifically the Singleton and Iterator patterns, that matched the application's constraints before writing any code. In the future, starting with a domain model UML diagram would remain a key first step, as it surfaces relationships and potential conflicts (like name uniqueness across entities) before they become bugs. Pairing that with a structured evaluation table comparing platform options ensures that infrastructure decisions are driven by evidence rather than familiarity or habit.
