# Larva

Following the format of Smain's sheet:

## 1 - New Class: `Larva`

This matches the form of the `Ant` class:

```python
class Larva(Entity):
    def __init__(self, StartRow, StartColumn, NestInRow, NestInColumn):
        super().__init__(StartRow, StartColumn)
        self._NestRow = NestInRow
        self._NestColumn = NestInColumn
        self.growth_timer = 5
        self.coming_of_age = False

    def AdvanceStage(self, Nests, Ants, Pheromones):
        self.growth_timer -= 1

        if self.growth_timer <= 0:
            self.coming_of_age = True

        return Nests, Ants, Pheromones

    def GetDetails(self):
        return f"{super().GetDetails()}  Larva, growth timer: {self.growth_timer}"
```

In Smain's approach, he returns a flag from `AdvanceStage` along with the updated `Ants` list only; I think it is probably dodgy to change the return signature of the `AdvanceStage` method, so having an attribute that tells us that the Larva has matured feels nicer. I appreciate that the board's methods ride roughshod over this.

## 2 Amended `Simulation.AddFoodToNest` to spawn `Larva` when food sufficient

The only difference is that I arbitrarily decided that we could create a new `Larva` when the food level exceeded 300, and that this would then reduce the food level by that amount.

```python
    def AddFoodToNest(self, Food, Row, Column):
        for N in self._Nests:
            if N.GetRow() == Row and N.GetColumn() == Column:
                N.ChangeFood(Food)

                ## Added lines to spawn Larvae if there is enough food

                if N.GetFoodLevel() > 300:
                    self._Larvae.append(Larva(N.GetRow(), N.GetColumn(), N.GetRow(), N.GetColumn()))
                    N.ChangeFood(-300)
```

## 3 Change to `Simulation.__init__` to aggregate `Larva`

```python
        self._Larvae = []
```

## 4 Change to the `Simulation.AdvanceStage` to handle `Larva` maturing into `Ant`

This looks to see whether a `Larva` has matured, and if so replaces it with a `WorkerAnt`.

```python
            for L in self._Larvae:
                self._Nests, self._Ants, self._Pheromones = L.AdvanceStage(self._Nests, self._Ants, self._Pheromones)

                if L.coming_of_age:
                    self._Ants.append(WorkerAnt(L.GetRow(), L.GetColumn(), L.GetRow(), L.GetColumn()))
                    self._Larvae.remove(L)
```
Not sure why you do it in two stages in your code, Smain.

## 5 Add helpers and code to count `Larva` in the display options

This `GetNumberOfLarvaeInCell` matches the same methods for the `Ant` and `Pheremone` classes.

```python
    def GetNumberOfLarvaeInCell(self, C):
        Count = 0
        for P in self._Larvae:
            if P.InSameLocation(C):
                Count += 1
        return Count
```
This adds information about `Larva` to `Cell.GetCellDetails` in a manner analogous to the other classes:

```python
            ## Display info about Larvae

            if self.GetNumberOfLarvaeInCell(CurrentCell) > 0:
                Details += "LARVAE\n"
                for L in self._Larvae:
                    if L.InSameLocation(CurrentCell):
                        Details += L.GetDetails() + "\n"
                Details += "\n\n"

```
