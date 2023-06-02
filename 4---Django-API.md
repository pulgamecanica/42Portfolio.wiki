### How are we going to seed the data?

We will fetch intra API to seed the following Fields:
- Skills
- Projects
- Cursus
- CursusSkills (The skills that belong to cursus) (The various cursus where a skill belongs)
- ProjectCursus (The projects that belong to a cursus) (The various cursus where a project belongs)

***

### Intra has the following useful endpoints
<br>

> <h2>Skills</h2>
>
> [GET /v2/skills](https://api.intra.42.fr/apidoc/2.0/skills/index.html) <br>
> Return all the skills
>
> [GET /v2/cursus/:cursus_id/skills](https://api.intra.42.fr/apidoc/2.0/skills/index.html) <br>
> Return all the skills of the given Cursus
>
> [GET /v2/skills/:id](https://api.intra.42.fr/apidoc/2.0/skills/show.html) <br>
> Get a skill

***

> <h2>Cursus</h2>
>
> [GET /v2/cursus](https://api.intra.42.fr/apidoc/2.0/cursus/index.html) <br>
> Return all the cursus
>
> [GET /v2/cursus/:id](https://api.intra.42.fr/apidoc/2.0/cursus/show.html) <br>
> Get a cursus

***

> <h2>Projects</h2>
>
> [GET /v2/cursus/:cursus_id/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
> Return all the projects of the given Cursus
>
> [GET /v2/projects/:project_id/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
> Return all the projects of the given Project
>
> [GET /v2/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
> Return all the projects
>
> [GET /v2/me/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
> Return all the projects for the current resource owner
>
> <h3>ProjectUsers</h3>
>
> [GET /v2/projects/:project_id/projects_users](https://api.intra.42.fr/apidoc/2.0/projects_users/index.html) <br>
> Return all the projects users of the given Project
>
> [GET /v2/users/:user_id/projects_users](https://api.intra.42.fr/apidoc/2.0/projects_users/index.html) <br>
> Return all the projects users of the given User
>
> [GET /v2/projects_users](https://api.intra.42.fr/apidoc/2.0/projects_users/index.html) <br>
> Return all the projects users
>
>
> [GET /v2/projects_users/:id](https://api.intra.42.fr/apidoc/2.0/projects_users/show.html) <br>
> Get a projects user

***

### Thought Process

Intra 'element' in the following description stands for: [Cursus, Skills, Projects & Users]

But in this example we will not consider Users, that will be explained later.

It makes sense to update each intra 'element' individually with an async function.

- update/create the cursus using (consider pagination):
[GET /v2/cursus](https://api.intra.42.fr/apidoc/2.0/cursus/index.html)

- update/create the projects using (consider pagination):
[GET /v2/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html)

- update/create the skills using (consider pagination):
[GET /v2/skills](https://api.intra.42.fr/apidoc/2.0/skills/index.html)

*** 

After creating/updating all the intra 'elements' we can update their relations with each other.

To create relations between **_x_** and **_y_** (either **_x_** was added or removed from an element **_y_**)

- update/create ProjectCursus using: [GET /v2/cursus/:cursus_id/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
This will return all the projects of a cursus (consider pagination).

- update/create CursusSkill using: [GET /v2/cursus/:cursus_id/projects](https://api.intra.42.fr/apidoc/2.0/projects/index.html) <br>
This will return all the projects of a cursus (consider pagination).

<details>

```json
[
  {
  }
]
```

</details>

### Updating users

- update the registered users using:
[GET /v2/users/:id](https://api.intra.42.fr/apidoc/2.0/users/show.html)
