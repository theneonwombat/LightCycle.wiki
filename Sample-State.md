```javascript
{
  players: {
    1: {
      id: 1,
      playername: "tron",
      email: "hi_im_tron@gmail.com",
    },
    2: {
      id: 2,
      playername: "ram",
      email: "likearock@gmail.com", 
    }
  },
  routes: {
    1: {
      id: 1,
      totalDistance: 32,
      playerId: 2,
    },
    2: {
      id: 2,
      totalDistance: 7,
      playerId: 1,
    }
  },
  workouts: {
    1: {
      id: 1,
      duration: 37,
      type: "run",
      playerId: 1,
      routeId: 2,
      title: "to Manhattan and back",
      dateCompleted: "06/06/21"
    },
    2: {
      id: 2,
      type: "bike",
      duration: 245,
      playerId: 2,
      routeId: 1,
      title: "Beach ride!",
      dateCompleted: "07/04/21"
    }
  }
}
```