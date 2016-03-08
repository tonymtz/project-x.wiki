# Formula

```
newHp = currentHp - atk
```

# Example

Player's base stats:

```
hp: 5
speed: 3
atk: 1
jump: 500
gravity: 3
```

Sample enemy:
```
hp: 2
speed: 3
atk: 1
```

## When Player attacks for the first time

Enemy loses 1hp because
```
Enemy.hp = Enemy.hp - Player.atk // Enemy.hp = 2 - 1 = 1
```

## When Player receives an first attack

Player loses 1hp because
```
Player.hp = Player.hp - Enemy.atk // Player.hp = 5 - 1 = 4
```

## When player attacks for the second time

Enemy dies because
```
Enemy.hp = Enemy.hp - Player.atk // Then Enemy.hp = 0
```