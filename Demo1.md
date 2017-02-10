Here we consider toy problem that consists of a 10-dimensional quadratic function. For details on the problem, see section 3.1 in [4]. The script `build_pces.py` construct a 1d Legendre PCE with respect to the input variable that is induced from the projection of the 10d input. The following figures should be produced:


The script `test_projection.py` computes the known projection vector by making use of the `ActiveSubspaceAdaptation` class capabilities.