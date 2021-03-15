```javascript
{
  users: {
    1: {
      id: 1,
      username: "tron",
      email: "hi_im_tron@gmail.com",
    },
    2: {
      id: 2,
      username: "ram",
      email: "likearock@gmail.com", 
    }
  },
  routes: {
    1: {
      id: 1,
      totalDistance: 32,
      userId: 2,
    },
    2: {
      id: 2,
      totalDistance: 7,
      userId: 1,
    }
  },
  workouts: {
    1: {
      id: 1,
      duration: 37,
      type: "run",
      userId: 1,
      routeId: 2,
      title: "to Manhattan and back",
      dateCompleted: "06/06/21"
    },
    2: {
      id: 2,
      type: "bike",
      duration: 245,
      userId: 2,
      routeId: 1,
      title: "Beach ride!",
      dateCompleted: "07/04/21"
    }
  }
}
```