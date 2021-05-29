When returning availability in your results (see `out_no_browser.json` or `out.json` file)

If you cannot determine the number of appointments on a given day, then just return:
```
      "availability": {},
      "hasAvailability": true,
```

If you know the number of appointments (but not which day), then you can return:
```
      "availability": {},
      "hasAvailability": true,
      "totalAvailability": 25,

```

If you know how many appointments are available each day _and they all share one sign up link,_ then you can return:
```
      "signUpLink": "https://glfhccovid19iz.as.me/schedule.php?location=700+Essex+Street%2C+Lawrence+MA",
      "availability": {
        "04/22/2021": {
          "hasAvailability": true,
          "numberAvailableAppointments": 5
        },
        "04/23/2021": {
          "hasAvailability": true,
          "numberAvailableAppointments": 20
        }
      },
      "hasAvailability": true,
```

If you know how many appointments are available each day _and they have a different sign up link for each day,_ then you can return:
```
      "availability": {
        "04/22/2021": {
          "hasAvailability": true,
          "numberAvailableAppointments": 5
          "signUpLink": "https://glfhccovid19iz.as.me/schedule.php?location=700+Essex+Street%2C+Lawrence+MA"
        },
        "04/23/2021": {
          "hasAvailability": true,
          "numberAvailableAppointments": 20
          "signUpLink": "https://glfhccovid19iz.as.me/schedule.php?location=700+Essex+Street%2C+Lawrence+MA"
        }
      },
      "hasAvailability": true,
```