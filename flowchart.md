# Flowchart: Calculate Average Score

The flowchart describes the process of calculating the average of three
subject scores.

``` mermaid
flowchart TD
    A([Begin]) --> B[/Input maths/]
    B --> C[/Input physics/]
    C --> D[/Input chemistry/]
    D --> E[Average = (maths + physics + chemistry) / 3]
    E --> F[/Display Average/]
    F --> G([End])
```
