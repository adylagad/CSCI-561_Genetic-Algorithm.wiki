# Quick Start Tutorial

Get your genetic algorithm running in **5 minutes**!

## Prerequisites

- Python 3.7+
- pip installed

## Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/CSCI-561_Genetic-Algorithm.git
cd CSCI-561_Genetic-Algorithm
```

## Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 3: Run the Algorithm

```bash
python main.py
```

That's it! You should see output like:

```
Starting Genetic Algorithm...
Generation 100: Best Cost = 85432.12
Generation 200: Best Cost = 72156.89
...
================================================================
RESULTS
================================================================
Optimal Cost: 62308.19
```

## Step 4: Understand the Output

The algorithm will show:
- **Optimal Tour**: The best route found visiting all cities
- **Optimal Cost**: Total distance of the tour
- **Statistics**: Generations run, convergence info, etc.

## Next Steps

- [Customize Configuration](Configuration-Guide) - Change mutation rate, generations, etc.
- [Try Different Operators](Custom-Operators) - Use PMX crossover or nearest neighbor initialization
- [Understand the Algorithm](GA-Explained) - Learn how it works under the hood

## Troubleshooting

**Problem**: `ModuleNotFoundError: No module named 'genetic_algorithm'`
- **Solution**: Make sure you're running from the project root directory

**Problem**: Algorithm runs very slowly
- **Solution**: Reduce `number_of_generations` in config or use fewer cities

**Problem**: Solution quality is poor
- **Solution**: Increase `number_of_generations` or try different initialization (NearestNeighbor)

See [Troubleshooting](Troubleshooting) for more help.