## Welcome to the 42Portfolio wiki! 🏠 

> This Documentation is relative to the REST API which we use for the project.
>
> The Documentations is also relative to the REACT components we built.
>
> You can also expect some tips and tools that can help you familiarize with the project.

***

#### First and foremost the DataBase structure looks something like this: 📚

<img width="1627" alt="Screenshot 2023-04-22 at 18 34 19" src="https://user-images.githubusercontent.com/28810331/233801109-3ff5f317-cbe6-4d33-be71-11f01dfc856c.png">

> This Database is trying to mimic the intra database, this will allow us to have a lot of flexibility and good integration.

🧠 Have in mind that everything on our application is around the user.

👤 That is why you should expect a lot of accessors on the User class and not so many on the other classes.

💡 For example, it will be very convenient to return all the projects of a User.

😖 And not so much to return all the Users who completed a project.

That is, in this specific context.

***

I suggest you to visualize the DataBase divided in 5 parts:

> 🔴 `Cursus`
>
> 🟢 `Skills`
>
> 🟦 `Projects`
>
> 🟡 `Users`
>
> 🟠 `CursusUsers`

***
> Cursus
![42Portfolio-Cursus](https://user-images.githubusercontent.com/28810331/233805083-770c49fa-f4c9-4da6-a17c-f587164915f8.png)
> Skills
![42Portfolio-Skills](https://user-images.githubusercontent.com/28810331/233805088-8aa402a2-a141-4753-831d-04075dc67222.png)
> Project
![42Portfolio-Project](https://user-images.githubusercontent.com/28810331/233805087-11d2f137-2dd4-4188-bf78-5ed3b852ac97.png)
> User
![42Portfolio-User](https://user-images.githubusercontent.com/28810331/233805089-376381a7-48d7-4645-9f25-91c9194141b5.png)
> CursusUser
![42Portfolio-CursusUser](https://user-images.githubusercontent.com/28810331/233805085-8432322e-75a7-47d8-b5c2-3eb822e483da.png)

***

![42Portfolio-All](https://user-images.githubusercontent.com/28810331/233805023-43a7164e-49b7-405c-9933-529ca9c6388f.png)