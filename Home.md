Welcome to the 2D-game-engine wiki!

```
class House(GameObject):
    def __init__(
        self,
        x_coordinate=None,
        y_coordinate=None,
        bitmap=pygame.image.load("./img/rock.png"),
    ):
        GameObject.__init__(self, x_coordinate, y_coordinate, bitmap)
```