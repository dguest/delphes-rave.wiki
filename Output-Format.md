# Text File Output Format #

## Basic Idea ##

The jets are described by a lot of parameters, the one that gives the
target value is called "flavor". The text files are formatted with one
line per jet. The comma separated list is as follows:

```
jet_pt, jet_eta, flavor, <14 comma separated discriminants>,
[{primary_track}, {primary_track}, ...],
[{secondary_track}, {secondary_track}, ...]
```

The first three are of general interest, the `<14 comma separated
discriminants>` are "high-level" variables, and the following
(variable length) lists are "medium-level" variables.

## More on the discriminants ##

### High Level ###

The 14 comma separated discriminants are divided into two groups,
surrounded by `{}`

```
{tracking_variables}, {vertex_variables}
```

Where the `{tracking_variables}` are

```
track_2_d0_significance, track_3_d0_significance,
track_2_z0_significance, track_3_z0_significance,
n_tracks_over_d0_threshold, jet_prob, jet_width_eta, jet_width_phi
```

and the `{vertex_variables}` are

```
vertex_significance, n_secondary_vertices, n_secondary_vertex_tracks,
delta_r_vertex, vertex_mass, vertex_energy_fraction
```

### Medium and Low Level ###

The medium-level variables are organized as

```
[{primary_track_1}, {primary_track_2}, ... {secondary_track_1}, {secondary_track_2}, ...]
```

where `{primary_track}` and `{secondary_track}` groups are organized
as

```
{{track_variables}, {track_covariance}, {track_weight}, {vertex_variables}}
```

The track variables are given by

```
D0, Z0, PHI, THETA, QOVERP
```

Track covariance is given by:

```
D0D0, 
Z0D0, Z0Z0, 
PHID0, PHIZ0, PHIPHI, 
THETAD0, THETAZ0, THETAPHI, THETATHETA,
QOVERPD0, QOVERPZ0, QOVERPPHI, QOVERPTHETA, QOVERPQOVERP
```

The `track_weight` is related to how strongly the track is associated the corresponding vertex---a higher value means the track is a better fit to the vertex.

Vertex variables are taken from the vertex that the track is
associated to, and can therefore be identical for several tracks. The
variables are as follows:

```
mass, displacement, delta_eta_jet, delta_phi_jet,
displacement_significance
```

In the case of primary vertex tracks, the `mass` is calculated only using
only tracks in the jet. Both `displacement` and `displacement_significance`
are set to zero, and the `delta_*_jet` variables are set to NaN, since
the angular separation between the jet axis and the jet origin is undefined.

# Much more information about the variables #

#### Jet Properties ####

("jet_properties" in the HDF5 file): these describe the location of
the jet in our detector and the "true flavor" of the jet:

   + `pt`: jet momentum transverse to the beam line
   + `eta`: "[pseudorapidity][eta]": something like a momentum along
     the beam line
   + `flavor`: this is the "true" value for the type of jet, i.e. what
      we want to predict with the NN.

there are several flavors of jets we're interested in, but we can
start by calling all the ones with `flavor == 5` signal, and
everything else background. If it's easy we should really train our NN
with one output node each for flavors equal to 0, 4, 5, and 15,
though, since ATLAS would really like a jet tagger that can separate
all the flavors of jets.

#### Low-level Variables ####

working on this…


#### Medium Level Variables ####

There are basically two medium level variables: tracks and
vertices. Each vertex also contains a list of associated tracks, and
there's a collection of "primary vertex tracks" (those not associated
to any displaced vertices).

  - `primary_vertex_tracks`: this is a variable-length array of
    tracks. Each track contains the following variables:
   + `d0`: the amount by which the track "misses" the interaction
     point, in the transverse to beam axis direction. We're interested
     in this quantity because tracks that miss the interaction point
     are more likely to come from a displaced vertex.
   + `z0`: same as d0, but along the beam axis.
   + `d0_uncertainty`: uncertainty in d0
   + `z0_uncertainty`: same, for z0
   + `pt`: track momentum transverse to the beam axis
   + `delta_eta_jet`: separation between the jet and the track, in the
     "eta" coordinate.
   + `delta_phi_jet`: same, for the "phi" coordinate.
   + `weight`: roughly the probability that a track is associated to
     the "primary vertex" (the one at the interaction point, not to be
     confused with the "secondary vertex" we get from unstable
     particle decays).

  - `secondary_vertices`: this is a variable-length array of
    reconstructed vertices. There are usually between 0 and 2 of these
    in a jet, but there can be more (usually not real ones). The
    properties of each vertex are:
   + `mass`: a fun property of special relativity is that it allows us
     to calculate the mass of the decaying particle based on the
     energy and momentum of the outgoing tracks. Some particles don't
     turn into tracks, though, so this mass isn't actually the
     particle mass, just something close that works well as a
     discriminant.
   + `displacement`: how far the vertex is from the interaction
     point. More displaced vertices are unlikely to be reconstructed
     "by accident".
   + `delta_eta_jet`: angular separation between the jet and the
     vertex, in the "eta" coordinate.
   + `delta_phi_jet`: angular separation between the jet and the
     vertex, in the "phi" coordinate.
   + `displacement_significance`: similar to the displacement, but
     this is the displacement divided by the uncertainty in the
     displacement.
   + `associated_tracks`: variable-length array of tracks associated
     to this vertex. The tracks are described by the same parameters
     as used to describe the `primary_vertex_tracks` above. Note that
     some tracks are associated to multiple vertices. Also, in this
     case the `weight` is the probability of the track coming from the
     displaced vertex (not from the "primary vertex" as in the above
     case).


#### High level variables ####

 - **high-level tracking** ("tracking" in the HDF5 file): these
   variables are a high level summary of the properties of the
   individual tracks. These variables tend to distill a lot of
   complicated track information into simple summary parameters. As
   such we think they would be a good candidate for removal.
   + `track_2_d0_significance`: tells how much a track "misses" the
     original interaction point by. We can rank the tracks by this
     significance and then take the second highest one as a proxy for
     all the track information.
   + `track_3_d0_significance`: same as above, but for the
     third-highest ranked track.
   + `track_2_z0_significance`: d0 is transverse to the beam line, z0
     is along it, so this is the complementary coordinate to the one
     above.
   + `track_3_z0_significance`: same as above, but for the
     third-highest ranked track.
   + `n_tracks_over_d0_threshold`: rather than taking the nth highest
     d0 or z0, we can count the number of tracks in which the value is
     over some threshold. In our case this is 1.8.
   + `jet_prob`: this is an algorithm which ATLAS uses to combine the
     d0 significance of all the tracks in the jet. It's basically a
     product of the likelihood that each track comes from the
     interaction point, so a lower value means the track is less
     likely to be from a displaced vertex (our signal).
   + `jet_width_eta`: the "width" of the track distribution for this
     jet, in the eta coordinate I mentioned above.
   + `jet_width_phi`: same as above, but in the "phi" coordinate. The
     detector has approximate cylindrical symmetry, so we don't expect
     any interesting behavior as a function of phi, but the width of
     jets in this coordinate can be interesting.


 - **high-level vertex** ("vertex" in the HDF5 file): these parameters
   describe any reconstructed vertices in the jet. As a reminder, we
   reconstruct the vertex from the tracks, so in principle this
   information is also contained in the tracks. Note that sometimes
   we're not able to reconstruct any vertex. This is perfectly normal,
   especially in jets with `flavor == 0`, since a lot of jets don't
   have a displaced vertex in the first place. When there is no
   vertex, these values will be set to -inf (for floats) or -1 (for
   ints).
   + `vertex_significance`: the reconstructed vertex displacement
     divided by the uncertainty in the displacement.
   + `n_secondary_vertices`: number of reconstructed vertices. This
     should only be 1 in this particular file, since I've set the
     vertex reconstruction code to only build one vertex, but it may
     change in the future.
   + `n_secondary_vertex_tracks`: the number of tracks associated to
     this reconstructed vertex (as opposed to the interaction
     point). A reconstructed vertex with a lot of tracks is unlikely
     to be a fluke.
   + `delta_r_vertex`: this is basically the angular separation
     between the vertex and the jet. It's in our weird (eta, phi)
     coordinates, so it also has the weird name (delta R).
   + `vertex_mass`: same mass as in the medium-level variables.
   + `vertex_energy_fraction`: what fraction of the energy in all the
     tracks in the jet is contained in tracks associated to the
     displaced vertex.

[eta]: https://en.wikipedia.org/wiki/Pseudorapidity
