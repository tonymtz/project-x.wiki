# Dummy
Walks thru the floor until collision with a wall *(tag#Ground)* then toggles its direction.
```
hp: 1
speed: 2
atk: 1
exp: 100
```

# Walker
Stands and moves randomly. It walks until there's no more ground *(tag#Ground)* or it collides with a wall *(tag#Ground)*, then it toggles its direction.
```
hp: 2
speed: 3
atk: 2
exp: 200
```

# Shooter
This stands and change its facing to the player's position *(tag#Player)*. Shoots every 2sg towards player's position.
```
hp: 1
speed: NA
atk: 1
exp: 100
```

# Shelter
Walks randomly until there's no more ground *(tag#Ground)*. It hides when hit. This never dies.
```
hp: NA
speed: 1
atk: 1
exp:300
```