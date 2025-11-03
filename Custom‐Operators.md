# Custom Operators Tutorial

Learn how to create and use custom genetic operators.

## 🎯 Why Custom Operators?

Different problems may benefit from different:
- **Crossover strategies** - How to combine parents
- **Mutation strategies** - How to introduce variation
- **Selection strategies** - How to choose parents
- **Initialization strategies** - How to create initial population

## 📝 Step-by-Step: Creating a Custom Crossover

### Step 1: Import the Interface

```python
from genetic_algorithm.core.interfaces import CrossoverOperator
from genetic_algorithm.core.types import Tour, Population, FloatList
from genetic_algorithm.operators import SelectionOperator
```

### Step 2: Create Your Class

```python
class EdgeRecombinationCrossover(CrossoverOperator):
    """Edge Recombination Crossover for TSP."""
    
    def __init__(self, selection: SelectionOperator):
        self.selection = selection
```

### Step 3: Implement the `cross()` Method

```python
def cross(self, parent1: Tour, parent2: Tour) -> Tour:
    """
    Create offspring using edge recombination.
    
    Args:
        parent1: First parent tour
        parent2: Second parent tour
        
    Returns:
        Offspring tour
    """
    # Build edge map
    edge_map = self._build_edge_map(parent1, parent2)
    
    # Construct offspring
    offspring = []
    current_city = parent1[0]  # Start with first city
    
    while len(offspring) < len(parent1):
        offspring.append(current_city)
        
        # Remove current city from edge map
        for city in edge_map:
            if current_city in edge_map[city]:
                edge_map[city].remove(current_city)
        
        # Choose next city (with fewest edges)
        neighbors = edge_map.get(current_city, [])
        if neighbors:
            current_city = min(neighbors, 
                             key=lambda c: len(edge_map.get(c, [])))
        else:
            # Pick random unvisited city
            unvisited = [c for c in parent1 if c not in offspring]
            if unvisited:
                current_city = unvisited[0]
    
    return offspring

def _build_edge_map(self, parent1: Tour, parent2: Tour) -> dict:
    """Build adjacency map from both parents."""
    edge_map = {}
    
    for tour in [parent1, parent2]:
        for i in range(len(tour)):
            city = tour[i]
            prev_city = tour[i-1]
            next_city = tour[(i+1) % len(tour)]
            
            if city not in edge_map:
                edge_map[city] = []
            
            edge_map[city].extend([prev_city, next_city])
    
    # Remove duplicates
    for city in edge_map:
        edge_map[city] = list(set(edge_map[city]))
    
    return edge_map
```

### Step 4: Implement the `apply()` Method

```python
def apply(self, population: Population, population_size: int,
          probabilities: FloatList) -> Population:
    """Apply crossover to entire population."""
    new_population = []
    
    for _ in range(population_size):
        # Select parents
        parent1, parent2 = self.selection.select(probabilities, population)
        
        # Create offspring
        offspring = self.cross(parent1, parent2)
        new_population.append(offspring)
    
    return new_population
```

### Step 5: Use Your Custom Operator

```python
from genetic_algorithm.core import GeneticAlgorithm
from genetic_algorithm.operators import SwapMutation, RouletteWheelSelection
from genetic_algorithm.evaluation import DistanceBasedFitness
from genetic_algorithm.initialization import RandomInitializer
from config.config import GAConfig

# Setup
config = GAConfig()
selection = RouletteWheelSelection()
crossover = EdgeRecombinationCrossover(selection)  # Your custom operator!
mutation = SwapMutation(config.mutation_rate)
fitness = DistanceBasedFitness()
initializer = RandomInitializer()

# Run
ga = GeneticAlgorithm(config, crossover, mutation, fitness, initializer)
tour, cost, prob = ga.run(cities, tour_size)
```

## 🧪 Testing Your Operator

Always test your custom operator:

```python
import unittest

class TestEdgeRecombinationCrossover(unittest.TestCase):
    def test_offspring_validity(self):
        """Test that offspring contains all cities exactly once."""
        parent1 = [(0,0,0), (1,1,1), (2,2,2), (3,3,3)]
        parent2 = [(2,2,2), (0,0,0), (3,3,3), (1,1,1)]
        
        selection = RouletteWheelSelection()
        crossover = EdgeRecombinationCrossover(selection)
        offspring = crossover.cross(parent1, parent2)
        
        # Check all cities present
        self.assertEqual(set(offspring), set(parent1))
        
        # Check no duplicates
        self.assertEqual(len(offspring), len(set(offspring)))
```

## 📚 More Examples

### Custom Mutation: Inversion Mutation

```python
from genetic_algorithm.core.interfaces import MutationOperator
import random

class InversionMutation(MutationOperator):
    """Reverses a random segment of the tour."""
    
    def __init__(self, mutation_rate: float):
        self.mutation_rate = mutation_rate
    
    def mutate(self, population: Population) -> Population:
        mutated = []
        
        for tour in population:
            if random.random() < self.mutation_rate:
                # Select random segment
                i, j = sorted(random.sample(range(len(tour)), 2))
                
                # Reverse segment
                new_tour = tour[:i] + tour[i:j+1][::-1] + tour[j+1:]
                mutated.append(new_tour)
            else:
                mutated.append(tour)
        
        return mutated
```

### Custom Selection: Tournament Selection

```python
from genetic_algorithm.core.interfaces import SelectionOperator
import random

class TournamentSelection(SelectionOperator):
    """Select best from random tournament."""
    
    def __init__(self, tournament_size: int = 3):
        self.tournament_size = tournament_size
    
    def select(self, probabilities: FloatList, 
               population: Population) -> Parents:
        """Run two tournaments to select two parents."""
        
        def run_tournament():
            # Pick random candidates
            candidates = random.sample(
                list(enumerate(probabilities)), 
                self.tournament_size
            )
            # Return best
            best_idx = max(candidates, key=lambda x: x[1])[0]
            return population[best_idx]
        
        parent1 = run_tournament()
        parent2 = run_tournament()
        
        return (parent1, parent2)
```

## 💡 Tips for Custom Operators

1. **Always maintain tour validity** - All cities visited exactly once
2. **Test edge cases** - Empty tours, single city, two cities
3. **Document your approach** - Explain the algorithm
4. **Benchmark performance** - Compare with existing operators
5. **Consider time complexity** - Avoid O(n³) or worse operations

## 🎯 Next Steps

- [Performance Tuning](Performance-Tuning) - Optimize your operators
- [Algorithm Analysis](Algorithm-Analysis) - Understand operator impact
- [API Reference](API-Reference) - Full interface documentation

## 📖 Related Pages

- [Crossover Operators](Crossover-Operators)
- [Mutation Operators](Mutation-Operators)
- [Selection Operators](Selection-Operators)