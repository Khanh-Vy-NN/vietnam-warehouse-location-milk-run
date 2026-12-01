# vietnam-warehouse-location-milk-run
# Vietnam Warehouse Location and Mekong Delta Milk-Run

This project applies location analysis and route optimization to a dataset
of 63 Vietnamese provinces and cities. It compares two candidate warehouse
locations for Northern, Central, and Southern Vietnam, then builds a
closed milk-run route for 13 Mekong Delta locations.

## Project Questions

1. Where should a warehouse be located to serve each region?
2. How do the candidate locations change when the objective minimizes
   squared distance versus total distance?
3. What is the shortest closed route from the Southern warehouse through
   the Mekong Delta locations and back to the warehouse?

## Methods

### Regional Warehouse Location

Each province or city is given equal weight because the dataset does not
include shipment volume or delivery frequency.

Two models are compared for each region:

- **Centroid:** minimizes the sum of squared Euclidean distances.
- **Geometric median:** minimizes the sum of Euclidean distances.

The geometric median location is also used as the depot for the Mekong
Delta route.

### Mekong Delta Milk-Run

The route includes the Southern warehouse and 13 Mekong Delta locations.
A binary decision variable indicates whether the vehicle travels directly
between each pair of locations. The model minimizes total route distance
and uses Miller-Tucker-Zemlin constraints to eliminate subtours.

The tour starts at the Southern warehouse, visits each location once,
and returns to the warehouse. The Folium map displays the optimized route
and an animated truck marker.

## Warehouse Results

The following results use the coordinate data and equal weights for all
locations. Distances are calculated in coordinate degrees.

| Region | Locations | Centroid (latitude, longitude) | Geometric median (latitude, longitude) | Centroid total distance | Geometric median total distance |
|---|---:|---|---|---:|---:|
| North | 25 | (21.375395, 105.552960) | (21.255979, 105.739742) | 26.813775 | 26.511653 |
| Central | 19 | (14.822139, 107.738764) | (14.352214, 108.012333) | 47.972861 | 46.927453 |
| South | 19 | (10.370518, 106.117337) | (10.308644, 106.122544) | 15.595144 | 15.553224 |

## Tools

- Python
- pandas and NumPy
- Gurobi Optimizer
- Folium
- Jupyter Notebook

## Run the Notebook

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Make sure `e11(1).xlsx` is in the project folder. The workbook should
   contain the `Final` sheet with the cleaned province and city coordinates.

3. Open the notebook in Jupyter or VS Code and run the cells in order.

4. Gurobi must be installed and licensed to run the optimization models.

## Project Files

```text
vietnam-warehouse-location-milk-run/
├── README.md
├── requirements.txt
├── e11_milk_run.ipynb
└── e11(1).xlsx
```

## Assumptions and Limitations

- The project follows the mentor's Euclidean-distance approach using
  latitude and longitude directly. Distances are therefore in coordinate
  degrees, not kilometers.
- The route lines on the map connect locations directly. They do not
  follow real roads or represent driving distance or travel time.
- All locations have equal weight. Shipment volumes, delivery frequency,
  vehicle capacity, delivery time windows, and road-network constraints
  are not included.
- The truck animation is a visual representation of the optimized
  straight-line route.

The project was developed as a learning exercise based on a mentor's
warehouse-location and TSP example.
