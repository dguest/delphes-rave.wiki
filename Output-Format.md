# Text File Output Format #

## Basic Idea ##

The jets are described by a lot of parameters, the one that gives the target value is called "flavor". The text files are formatted with one line per jet. The comma separated list is as follows:

```
jet_pt, jet_eta, flavor, <14 comma separated discriminants>, [{primary_track}, {primary_track}, ...], [{vertex}, {vertex}, ...]
```

The first three are of general interest, the `<14 comma separated discriminants>` are "high-level" variables, and the following (variable length) lists are "medium-level" variables.

## More on the discriminants ##

### High Level ###

The 14 comma separated discriminants are divided into two groups, surrounded by `{}`

```
{tracking_variables}, {vertex_variables}
```

Where the `{tracking_variables}` are

```
track_2_d0_significance, track_3_d0_significance, track_2_z0_significance, track_3_z0_significance, n_tracks_over_d0_threshold, jet_prob, jet_width_eta, jet_width_phi
```

and the `{vertex_variables}` are 

```
vertex_significance, n_secondary_vertices, n_secondary_vertex_tracks, delta_r_vertex, vertex_mass, vertex_energy_fraction
```

### Medium Level ###

The medium-level variables are organized as

```
[{primary_track_1}, {primary_track_2}, ...], [{vertex_1}, {vertex_2}, ...]
```

where `{primary_track}` groups are organized as

```
d0, z0, d0_uncertainty, z0_uncertainty, pt, delta_phi_jet, delta_eta_jet, weight
```

and the `{vertex}` groups are organized as

```
mass, displacement, delta_eta_jet, delta_phi_jet, displacement_significance, [{associated_track_1}, {associated_track_2}, ...]
```

The variables in `{associated_track}` groups are the same as primary_track.
