
## Ground Range To Slant Range Conversion
For ground projected products, the ground range to slant range (GRSR) conversion can be performed using the GRSR polynomial coefficients (`GRSR_Coefficients`) stored in the metadata. Once applied, the slant range location of a specific pixel in the ground range can be calculated from:

$$
R_{slant}(j)=\sum_{k=0}^{p+1} C_k ((j-1)\delta_r)^k,\qquad j=[1...n]
$$

Where:

* $R_{slant}(j)$ is the slant range for the $j$-th ground range pixel
* $p$ is the order of the ground range to slant range polynomial (`grsr_poly_order` in the metadata)
* $C_k$ is the $k$-th polynomial coefficient
* $\delta_r$ is the ground range spacing (`range_spacing` in the metadata)

!!! note "Cloud Optimized GeoTIFF products"
    In Cloud Optimized GeoTIFF products the coefficients are stored in `iceye:ground_to_slant_coeff` (lowest order first) and the ground range spacing in `sar:pixel_spacing_range`. The polynomial takes the same argument as above: the ground range distance from the near range edge, in metres.

## Ground Range To Incidence Angle Conversion
The nominal incidence angle is the angle between a given slant range and the WGS84 ellipsoid. This should not be confused with the *local incidence angle*, which  is references to the local terrain. It is calculated from a polynomial stored in the metadata. The argument of that polynomial is not the same in legacy products and in Cloud Optimized GeoTIFF products.

### Legacy products

In legacy products (XML metadata), the incidence angle can be calculated from the ground range using the `Incidence_Angle_Coefficients` in the metadata and:

$$
\theta(j)=\sum_{k=0}^{p+1} C_k ((j-1)\delta_r)^k,\qquad j=[1...n]
$$

Where:

* $\theta(j)$ is the incidence angle for the $j$-th ground range pixel
* $p$ is the order of the ground range to incidence angle polynomial (`incidence_angle_poly_order` in the metadata)
* $C_k$ is the $k$-th polynomial coefficient
* $\delta_r$ is the ground range spacing (`range_spacing` in the metadata)

### Cloud Optimized GeoTIFF products

In Cloud Optimized GeoTIFF products (JSON metadata), the coefficients are stored in `iceye:incidence_angle_coeffs` and the polynomial is a function of the range pixel index, not of the ground range distance:

$$
\theta(i)=\sum_{k=0}^{3} C_k\, i^k,\qquad i=[0...n-1]
$$

Where:

* $\theta(i)$ is the incidence angle, in degrees, for the range pixel with index $i$
* $i$ is the zero-based range pixel index of the product, with $i=0$ at near range and $i=n-1$ at far range
* $n$ is the number of range pixels
* $C_k$ is the $k$-th coefficient in `iceye:incidence_angle_coeffs`, stored lowest order first (four coefficients, third order polynomial)

The pixel index is used directly: it must not be multiplied by the range pixel spacing. Evaluating the polynomial at $i=0$ and $i=n-1$ reproduces `iceye:incidence_angle_near` and `iceye:incidence_angle_far`.

!!! note
    To obtain coefficients that take the ground range distance in metres, as in legacy products, divide each coefficient of a ground range product by the corresponding power of the range pixel spacing: $C_k^{m} = C_k / \delta_r^k$, where $\delta_r$ is `sar:pixel_spacing_range`.
