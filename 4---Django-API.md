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

***

<details>

<summary>Skills details</summary>

<br>

```curl
curl -H "Authorization: Bearer Your_Access_Token" "https://api.intra.42.fr/v2/skills?sort=name&per_page=20&page=1"
```

```json
[
  {
    "id": 14,
    "slug": "adaptation-creativity",
    "name": "Adaptation & creativity",
    "created_at": "2014-12-04T14:38:04.450Z"
  },
  {
    "id": 1,
    "slug": "algorithms-ai",
    "name": "Algorithms & AI",
    "created_at": "2014-11-02T17:49:33.624Z"
  },
  {
    "id": 19,
    "slug": "basics",
    "name": "Basics",
    "created_at": "2015-04-20T13:59:08.396Z"
  },
  {
    "id": 69,
    "slug": "bio-technologies",
    "name": "Bio-Technologies",
    "created_at": "2022-05-07T16:40:25.256Z"
  },
  {
    "id": 70,
    "slug": "blockchain",
    "name": "Blockchain",
    "created_at": "2022-05-07T16:42:05.879Z"
  },
  {
    "id": 16,
    "slug": "company-experience",
    "name": "Company experience",
    "created_at": "2014-12-04T14:38:32.898Z"
  },
  {
    "id": 12,
    "slug": "db-data",
    "name": "DB & Data",
    "created_at": "2014-12-04T14:37:43.724Z"
  },
  {
    "id": 8,
    "slug": "functional-programming",
    "name": "Functional programming",
    "created_at": "2014-12-04T14:35:45.063Z"
  },
  {
    "id": 66,
    "slug": "go",
    "name": "Go",
    "created_at": "2021-07-01T06:19:54.493Z"
  },
  {
    "id": 5,
    "slug": "graphics",
    "name": "Graphics",
    "created_at": "2014-11-19T20:34:22.011Z"
  },
  {
    "id": 7,
    "slug": "group-interpersonal",
    "name": "Group & interpersonal",
    "created_at": "2014-12-04T14:35:38.149Z"
  },
  {
    "id": 2,
    "slug": "imperative-programming",
    "name": "Imperative programming",
    "created_at": "2014-11-02T17:50:29.828Z"
  },
  {
    "id": 62,
    "slug": "motion-design",
    "name": "Motion Design",
    "created_at": "2016-08-23T14:32:32.191Z"
  },
  {
    "id": 10,
    "slug": "network-system-administration",
    "name": "Network & system administration",
    "created_at": "2014-12-04T14:37:00.051Z"
  },
  {
    "id": 17,
    "slug": "object-oriented-programming",
    "name": "Object-oriented programming",
    "created_at": "2014-12-04T14:39:14.614Z"
  },
  {
    "id": 13,
    "slug": "organization",
    "name": "Organization",
    "created_at": "2014-12-04T14:37:54.557Z"
  },
  {
    "id": 9,
    "slug": "parallel-computing",
    "name": "Parallel computing",
    "created_at": "2014-12-04T14:35:54.566Z"
  },
  {
    "id": 53,
    "slug": "python",
    "name": "Python",
    "created_at": "2015-11-04T10:58:42.165Z"
  },
  {
    "id": 3,
    "slug": "rigor",
    "name": "Rigor",
    "created_at": "2014-11-02T18:23:09.799Z"
  },
  {
    "id": 25,
    "slug": "ruby",
    "name": "Ruby",
    "created_at": "2015-09-20T13:28:00.757Z"
  },
  {
    "id": 11,
    "slug": "security",
    "name": "Security",
    "created_at": "2014-12-04T14:37:09.684Z"
  },
  {
    "id": 67,
    "slug": "self-awareness",
    "name": "Self-awareness",
    "created_at": "2021-08-31T10:27:45.690Z"
  },
  {
    "id": 26,
    "slug": "shell",
    "name": "Shell",
    "created_at": "2015-09-21T12:32:18.200Z"
  },
  {
    "id": 15,
    "slug": "technology-integration",
    "name": "Technology integration",
    "created_at": "2014-12-04T14:38:20.646Z"
  },
  {
    "id": 68,
    "slug": "testing",
    "name": "Testing",
    "created_at": "2022-01-26T11:13:34.668Z"
  },
  {
    "id": 4,
    "slug": "unix",
    "name": "Unix",
    "created_at": "2014-11-12T20:47:27.596Z"
  },
  {
    "id": 6,
    "slug": "web",
    "name": "Web",
    "created_at": "2014-12-04T14:34:41.155Z"
  },
  {
    "id": 63,
    "slug": "written-communication",
    "name": "Written Communication",
    "created_at": "2019-10-04T09:37:28.127Z"
  }
]
```

</details>

<details>

<summary>Cursus details</summary>

<br>

```curl
curl -H "Authorization: Bearer Your_Access_Token" "https://api.intra.42.fr/v2/cursus?sort=id&per_page=20&page=1"
```

```json
[
  {
    "id": 1,
    "created_at": "2014-11-02T16:43:38.480Z",
    "name": "42",
    "slug": "42",
    "kind": "main_deprecated"
  },
  {
    "id": 3,
    "created_at": "2015-04-20T07:39:49.050Z",
    "name": "Discovery Piscine",
    "slug": "discovery-piscine",
    "kind": "professional_training"
  },
  {
    "id": 4,
    "created_at": "2015-05-01T17:46:08.433Z",
    "name": "Piscine C",
    "slug": "piscine-c",
    "kind": "piscine_deprecated"
  },
  {
    "id": 5,
    "created_at": "2015-09-20T13:27:03.918Z",
    "name": "42partnerships",
    "slug": "42partnerships",
    "kind": "external"
  },
  {
    "id": 6,
    "created_at": "2015-09-21T12:36:09.128Z",
    "name": "Piscine C décloisonnée",
    "slug": "piscine-c-decloisonnee",
    "kind": "piscine_deprecated"
  },
  {
    "id": 7,
    "created_at": "2015-09-21T12:40:13.452Z",
    "name": "Piscine C à distance",
    "slug": "piscine-c-a-distance",
    "kind": "piscine_deprecated"
  },
  {
    "id": 8,
    "created_at": "2015-09-22T11:35:20.216Z",
    "name": "WeThinkCode_",
    "slug": "wethinkcode_",
    "kind": "main_deprecated"
  },
  {
    "id": 9,
    "created_at": "2015-11-04T10:58:13.979Z",
    "name": "C Piscine",
    "slug": "c-piscine",
    "kind": "piscine"
  },
  {
    "id": 10,
    "created_at": "2015-11-12T16:35:19.549Z",
    "name": "Formation Pole Emploi",
    "slug": "formation-pole-emploi",
    "kind": "main_deprecated"
  },
  {
    "id": 11,
    "created_at": "2015-12-08T11:59:17.803Z",
    "name": "BootCamp",
    "slug": "bootcamp",
    "kind": "piscine_deprecated"
  },
  {
    "id": 12,
    "created_at": "2016-08-23T14:37:59.752Z",
    "name": "Créa",
    "slug": "crea",
    "kind": "external"
  },
  {
    "id": 13,
    "created_at": "2017-02-01T14:25:42.300Z",
    "name": "42 Labs",
    "slug": "42-labs",
    "kind": "external_deprecated"
  },
  {
    "id": 14,
    "created_at": "2017-05-15T09:53:41.742Z",
    "name": "Technical Interview",
    "slug": "technical-interview",
    "kind": "test"
  },
  {
    "id": 15,
    "created_at": "2017-05-29T22:01:22.923Z",
    "name": "X-Mansion",
    "slug": "x-mansion",
    "kind": "external_deprecated"
  },
  {
    "id": 16,
    "created_at": "2017-06-06T21:13:39.178Z",
    "name": "X-Mansion-Namido",
    "slug": "x-mansion-namido",
    "kind": "external_deprecated"
  },
  {
    "id": 17,
    "created_at": "2017-08-28T23:27:49.646Z",
    "name": "H2S",
    "slug": "h2s",
    "kind": "external_deprecated"
  },
  {
    "id": 18,
    "created_at": "2017-12-15T22:31:21.361Z",
    "name": "Starfleet",
    "slug": "starfleet",
    "kind": "external_deprecated"
  },
  {
    "id": 19,
    "created_at": "2018-03-27T22:33:03.213Z",
    "name": "Atlantis",
    "slug": "atlantis",
    "kind": "external"
  },
  {
    "id": 20,
    "created_at": "2018-09-08T18:34:56.909Z",
    "name": "Boost",
    "slug": "boost",
    "kind": "external"
  },
  {
    "id": 21,
    "created_at": "2019-07-29T08:45:17.896Z",
    "name": "42cursus",
    "slug": "42cursus",
    "kind": "main"
  }
]
```

</details>

<details>

<summary>Projects details</summary>

<br>

```curl
curl -H "Authorization: Bearer Your_Access_Token" "https://api.intra.42.fr/v2/projects?sort=name&per_page=20&page=1"
```

```json
[
  {
    "id": 458,
    "name": "00",
    "slug": "piscine-c-decloisonnee-pide-jour-09-00",
    "difficulty": 0,
    "parent": {
      "name": "Jour 09",
      "id": 482,
      "slug": "piscine-c-decloisonnee-jour-09",
      "url": "https://projects.intra.42.fr/piscine-c-decloisonnee-jour-09/mine"
    },
    "children": [],
    "attachments": [],
    "created_at": "2015-09-21T14:43:38.230Z",
    "updated_at": "2023-05-16T08:20:52.939Z",
    "exam": false,
    "git_id": null,
    "repository": null,
    "recommendation": "forbidden",
    "cursus": [
      {
        "id": 6,
        "created_at": "2015-09-21T12:36:09.128Z",
        "name": "Piscine C décloisonnée",
        "slug": "piscine-c-decloisonnee",
        "kind": "piscine_deprecated"
      }
    ],
    "campus": [
      {
        "id": 1,
        "name": "Paris",
        "time_zone": "Europe/Paris",
        "language": {
          "id": 1,
          "name": "Français",
          "identifier": "fr",
          "created_at": "2014-11-02T16:43:38.466Z",
          "updated_at": "2023-06-01T08:48:03.513Z"
        },
        "users_count": 25946,
        "vogsphere_id": 1,
        "country": "France",
        "address": "96, boulevard Bessières",
        "zip": "75017",
        "city": "Paris",
        "website": "http://www.42.fr/",
        "facebook": "https://facebook.com/42born2code",
        "twitter": "https://twitter.com/42born2code",
        "active": true,
        "public": true,
        "email_extension": "42.fr",
        "default_hidden_phone": false
      }
    ],
    "videos": [],
    "project_sessions": [
      {
        "id": 192,
        "solo": true,
        "begin_at": "2015-10-22T15:00:00.000Z",
        "end_at": "2015-10-22T16:00:00.000Z",
        "estimate_time": "7 days",
        "difficulty": 0,
        "objectives": null,
        "description": null,
        "duration_days": null,
        "terminating_after": null,
        "project_id": 458,
        "campus_id": null,
        "cursus_id": null,
        "created_at": "2016-02-15T15:38:05.328Z",
        "updated_at": "2016-12-07T14:51:00.265Z",
        "max_people": null,
        "is_subscriptable": true,
        "scales": [],
        "uploads": [],
        "team_behaviour": "user",
        "commit": null
      }
    ]
  }
]
```

</details>

### Updating users

- update the registered users using:
[GET /v2/users/:id](https://api.intra.42.fr/apidoc/2.0/users/show.html)
