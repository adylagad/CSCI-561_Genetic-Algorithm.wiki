# Frequently Asked Questions

## General Questions

### Q: What is a Genetic Algorithm?
**A:** A genetic algorithm is an optimization technique inspired by natural evolution. It uses selection, crossover, and mutation to evolve better solutions over generations. See [GA Explained](GA-Explained) for details.

### Q: What is the Traveling Salesman Problem (TSP)?
**A:** TSP asks: "What is the shortest route visiting all cities exactly once and returning to the start?" It's NP-hard, meaning no known efficient exact algorithm exists for large instances. See [TSP Overview](TSP-Overview).

### Q: How long does it take to run?
**A:** Depends on configuration:
- Default (3500 gen, 500 cities): ~5 minutes
- Quick test (500 gen): ~1 minute
- High quality (10000 gen): ~20 minutes

See [Performance Tuning](Performance-Tuning) for optimization.

## Usage Questions

### Q: How do I run the algorithm?
**A:**
```bash
python main.py
```
See [Quick Start Tutorial](Quick-Start-Tutorial) for details.

### Q: How do I change the configuration?
**A:** Edit `config/default_config.json` or create custom config:
```python
config = GAConfig(mutation_rate=0.1, number_of_generations=5000)
```
See [Configuration Guide](Configuration-Guide).

### Q: Can I use my own city data?
**A:** Yes! Create a file like `input/my_cities.txt`:
```
<number_of_cities>
<x1> <y1> <z1>
<x2> <y2> <z2>
...
```
Then: `config = GAConfig(input_file="input/my_cities.txt")`

### Q: How do I use different operators?
**A:**
```python
# Use PMX crossover instead of Order Crossover
crossover = PMXCrossover(selection)

# Use Nearest Neighbor initialization
initializer = NearestNeighborInitializer()
```
See [Custom Operators](Custom-Operators).

## Troubleshooting

### Q: Why is my solution quality poor?
**A:** Try:
1. Increase `number_of_generations` to 5000+
2. Use `NearestNeighborInitializer` instead of `RandomInitializer`
3. Try `PMXCrossover` instead of `OrderCrossover`
4. Reduce `mutation_rate` to 0.02-0.03

### Q: Why is it running so slowly?
**A:** Try:
1. Reduce `number_of_generations` to 1000-2000
2. Set `population_size_multiplier` to 1
3. Use `RandomInitializer` (faster than NearestNeighbor)
4. Reduce `log_level` to "WARNING"

### Q: ModuleNotFoundError: No module named 'genetic_algorithm'
**A:** Make sure you're running from the project root directory:
```bash
cd CSCI-561_Genetic-Algorithm
python main.py
```

### Q: The algorithm isn't improving
**A:** Check:
1. Is `convergence_threshold` too low? Increase to 100+
2. Is `mutation_rate` too high? Reduce to 0.03-0.05
3. Is population too small? Increase `population_size_multiplier`

## Technical Questions

### Q: What crossover operators are available?
**A:** Built-in:
- **OrderCrossover (OX)** - Default, good general performance
- **PMXCrossover (PMX)** - Often better for TSP

You can create custom operators. See [Crossover Operators](Crossover-Operators).

### Q: Can I create my own operators?
**A:** Yes! Implement the abstract interfaces:
- `CrossoverOperator`
- `MutationOperator`
- `SelectionOperator`
- `PopulationInitializer`

See [Custom Operators Tutorial](Custom-Operators).

### Q: How is fitness calculated?
**A:** Fitness = 1 / (total tour distance). Lower distance = higher fitness = better solution.

### Q: What is convergence?
**A:** The algorithm converges when the best solution doesn't improve for `convergence_threshold` consecutive generations (default: 50).

### Q: Can I save the best tour?
**A:** Yes, it's returned from `ga.run()`:
```python
tour, cost, probability = ga.run(cities, tour_size)
# tour is the best tour found
```

### Q: How do I visualize the tour?
**A:** Use matplotlib:
```python
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Extract coordinates
x = [city[0] for city in tour]
y = [city[1] for city in tour]
z = [city[2] for city in tour]

ax.plot(x, y, z, 'b-o')
plt.show()
```

## Performance Questions

### Q: What's the best configuration?
**A:** Depends on your needs:
- **Fast**: 1000 gen, 1x pop, Random init
- **Balanced**: 3500 gen, 1x pop, NearestNeighbor init
- **Quality**: 10000 gen, 2x pop, NearestNeighbor init, PMX crossover

See [Performance Tuning](Performance-Tuning).

### Q: How can I make it faster?
**A:** 
1. Reduce generations
2. Use `RandomInitializer`
3. Reduce population size
4. Set `log_level="WARNING"`

### Q: How can I get better solutions?
**A:**
1. Increase generations to 5000-10000
2. Use `NearestNeighborInitializer`
3. Try `PMXCrossover`
4. Increase `convergence_threshold` to 100-200
5. Lower `mutation_rate` to 0.02-0.03

## Academic Questions

### Q: Can I use this for my assignment?
**A:** This code is fundamentally different from what was submitted for the original assignment. It serves as a **portfolio piece** and **learning resource**. If you're taking CSCI-561:
- ✅ Use it to learn concepts
- ✅ Understand the algorithms
- ❌ Don't copy it for your submission
- ❌ Write your own implementation

### Q: What makes this different from the original assignment?
**A:** This version has:
- Modular object-oriented architecture
- Strategy pattern and dependency injection
- Comprehensive test suite (40+ tests)
- Professional documentation
- Multiple operator implementations

The original submission was simpler, procedural code.

## Still Have Questions?

- Check the [API Reference](API-Reference)
- Read the [Architecture Deep Dive](Architecture-Deep-Dive)
- Open an issue on GitHub