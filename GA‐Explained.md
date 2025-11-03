# Genetic Algorithms Explained

A beginner-friendly guide to understanding genetic algorithms.

## 🧬 What is a Genetic Algorithm?

A genetic algorithm (GA) is an optimization technique inspired by natural evolution. It uses principles like:
- **Selection** (survival of the fittest)
- **Crossover** (reproduction)
- **Mutation** (random changes)

## 🔄 How Does It Work?

### 1. **Create Initial Population**

Start with random solutions (tours):
```
Tour 1: [City A → City B → City C → City D → City A]
Tour 2: [City B → City D → City A → City C → City B]
Tour 3: [City C → City A → City D → City B → City C]
...
```

### 2. **Evaluate Fitness**

Measure how good each solution is (shorter distance = better):
```
Tour 1: Distance = 1500km (Fitness = 1/1500)
Tour 2: Distance = 1200km (Fitness = 1/1200) ← Better!
Tour 3: Distance = 1800km (Fitness = 1/1800)
```

### 3. **Select Parents**

Choose better solutions more often (like natural selection):
```
Better fitness → Higher chance of being selected
Tour 2 has 60% chance
Tour 1 has 30% chance
Tour 3 has 10% chance
```

### 4. **Crossover (Reproduction)**

Combine two parents to create offspring:
```
Parent 1: [A → B → C → D → E]
Parent 2: [C → A → E → D → B]
         ↓ Crossover ↓
Offspring: [A → B → E → D → C]  (inherits from both)
```

### 5. **Mutation**

Randomly change some solutions to maintain diversity:
```
Before: [A → B → C → D → E]
After:  [A → D → C → B → E]  (B and D swapped)
```

### 6. **Repeat**

Continue for many generations until solution stops improving.

## 📊 Visual Example

```
Generation 1:  Best = 2000km
Generation 10: Best = 1500km ↓ improving
Generation 20: Best = 1200km ↓
Generation 50: Best = 980km  ↓
Generation 100: Best = 975km ← converged
Generation 200: Best = 975km (no change)
```

## 🎯 Why Does It Work?

1. **Good traits survive**: Better solutions have more children
2. **Combination explores**: Crossover finds new solution combinations
3. **Mutation prevents stagnation**: Random changes escape local optima
4. **Over time**: Population evolves toward better solutions

## 🔧 Key Parameters

- **Population Size**: More = better exploration, but slower
- **Mutation Rate**: Higher = more exploration, but unstable
- **Generations**: More = better solution, but takes longer
- **Crossover Type**: Different ways to combine parents

## 📚 Further Reading

- [TSP Problem Overview](TSP-Overview)
- [Architecture Deep Dive](Architecture-Deep-Dive)
- [Configuration Guide](Configuration-Guide)

## 💡 Try It Yourself

Run the algorithm and watch the cost decrease:
```bash
python main.py
```

Notice how the "Best Cost" improves over generations!