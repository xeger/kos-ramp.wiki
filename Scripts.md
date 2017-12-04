Scripts Index
=============

`APPROACH`
----------

### Parameters:
- None

This program is intended to be used as the last part of a rendezvous operation. Whenever your ship is near (about a few dozen km) from your target, you can `run approach` to match the speeds and get closer to about 150m of your target.

`CIRC_ALT`
----------

### Parameters:
Name | Type | Mandatory | Description
-----|------|-----------|------------
`alt`|Scalar| Yes | Desired orbit altitude in meters.

It will circularize your ship's orbit at the desired altitude. When starting in a circular orbit it will do a initial burn with `node_alt` and then use `node_peri` or `node_apo` to change periapsis or apoapsis respectively. When starting in an elliptical orbit, it will just adjust it with  `node_peri` and `node_apo`. 

`CIRC`
------

### Parameters:
- None

Circularizes the orbit in the next apsis. Just that simple.

`DEPART`
--------

### Parameters:
- `alt`: Desired orbit altitude in meters.