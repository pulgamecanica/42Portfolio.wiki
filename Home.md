## Welcome to the 42Portfolio wiki!

> This Documentation is relative to the REST API which we use for the project.
>
> The Documentations is also relative to the REACT components we built.
>
> You can also expect some tips and tools that can help you familiarize with the project.

***

#### 📚 First and foremost the DataBase structure looks something like this:

<img width="1627" alt="Screenshot 2023-04-22 at 18 34 19" src="https://user-images.githubusercontent.com/28810331/233801109-3ff5f317-cbe6-4d33-be71-11f01dfc856c.png">

> This Database is trying to mimic the intra database, this will allow us to have a lot of flexibility and good integration.

🧠 Have in mind that everything on our application is around the user.

👤 That is why you should expect a lot of accessors on the User class and not so many on the other classes.

💡 For example, it will be very convenient to return all the projects of a User.

😖 And not so much to return all the Users who completed a project.

That is, in this specific context.