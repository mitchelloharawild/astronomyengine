# Rotation Matrix from Equatorial of-Date to J2000 Ecliptic

Calculates a rotation matrix from equatorial of-date (EQD) to J2000 mean
ecliptic (ECL).

## Usage

``` r
astro_rotation_EQD_ECL(time)
```

## Arguments

- time:

  A POSIXct object representing the date and time.

## Value

A rotation matrix that converts EQD to ECL.

## Details

This is one of the family of functions that returns a rotation matrix
for converting from one orientation to another.

**Source**: EQD = equatorial system, using equator of date.

**Target**: ECL = ecliptic system, using equator at J2000 epoch.

## Examples

``` r
astro_rotation_EQD_ECL(Sys.time())
#>             [,1]         [,2]         [,3]
#> [1,] 0.999978082 -0.006620778 -0.000005152
#> [2,] 0.006072308  0.917448745 -0.397807651
#> [3,] 0.002638523  0.397798901  0.917468840
```
