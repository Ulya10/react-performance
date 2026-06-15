# Performance Optimization Report

## Baseline Measurements

### Interaction A: Sort countries

- **Commit duration**: 3.1 s
- **Render duration**: 963.5 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/baseline/sorting.PNG)

### Interaction B: Search countries

- **Commit duration**: 3.5 s
- **Render duration**: 442 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/baseline/search.PNG)

### Interaction C: Change year

- **Commit duration**: 3.3 s
- **Render duration**: 847.9 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/baseline/yearselect.PNG)

### Interaction D: Toggle column

- **Commit duration**: 2,8s
- **Render duration**: 750 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/baseline/columntoggle.PNG)

## Optimized Measurements

### Interaction A: Sort countries

- **Commit duration**: 2 s
- **Render duration**: 107 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/optimized/sorting.PNG)

### Interaction B: Search countries

- **Commit duration**: 2.6 s
- **Render duration**: 105.7 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/optimized/search.PNG)

### Interaction C: Change year

- **Commit duration**: 2.5 s
- **Render duration**: 60.6 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/optimized/changeyear.PNG)

### Interaction D: Toggle column

- **Commit duration**: 1.4 s
- **Render duration**: 92.7 ms
- **Screenshot**: ![screenshot](performance-starter/screenshots/optimized/togglecolumn.PNG)

## Summary of Improvements

| Interaction      | Baseline (ms) | Optimized (ms) | Improvement |
| ---------------- | ------------- | -------------- | ----------- |
| Sort countries   | 963.5         | 107            | 88.9%       |
| Search countries | 442           | 105.7          | 76.1%       |
| Change year      | 847.9         | 60.6           | 92.9%       |
| Toggle column    | 750           | 92.7           | 87.6%       |
| **Average**      | **750.9**     | **91.5**       | **86.4%**   |
