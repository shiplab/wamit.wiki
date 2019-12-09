# Analysis Wamit

With this module, it is possible to plot several wamit outputs as:

* Added Mass
* Potential Dampings
* Waves 1st order Forces
* Response amplitude operators
* Mean Drift Forces

```python
import analysis_wamit
```

## Added Mass

_Must be included_

## Potential Dampings

_Must be included_

## Waves 1st order Forces

_Must be included_

## Response amplitude operators

```python
rao = analysis_wamit.raos(plota=0, dof_plot=[1,2,3,4,5,6], inc_plot=[0,45,90,135,180])
```

Inputs:

* ```plota```    - flag to plot outputs
* ```dof_plot``` - degrees of freedom to plot
* ```inc_plot``` - headings to plot

## Mean Drift Forces

_Must be included_