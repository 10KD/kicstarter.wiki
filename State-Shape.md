## KICSTARTER Sample State Shape
````
{
  entities: {
    users: {
      32: {
        id: 32,
        username: "test_user"
      }
    }
    users: {
      35: {
        id: 35,
        username: "guest"
      }
    }
    projects: {
      21: {
        id:21
        category: "Comics",
        title: "notbatman",
        project_img_url: "aaa.com/232.jpg",
        short_blurb: "this comic is not about batman",
        funding_duration: 61,
        funding_goal: 999999,
        project_details: "when things were not about batman"
      }
    }
    projects: {
      24: {
        id:24
        category: "Dance",
        title: "21KickStreet",
        project_img_url: "aa.com/21kick.jpg",
        short_blurb: "inspired by 21jumpstreet",
        funding_duration: 10,
        funding_goal: 20000,
        project_details: "channing tatum's got nothing on these dancers"
      }
    }
  },
  errors: {    
    login: ["Incorrect Username or Password"]
  },
  session: {
    id: 32,
    username: "test_user"
  }
}
````