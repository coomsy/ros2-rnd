# Engineering Spec
> Got sidetracked, im leaving it here

# Math


Const:
- Size: 3x3x2
- Weight: ~ 

## Formulas
> TODO: Not Verified

### Calculating RPM
>   - v = Target velocity (in meters per second)
>   - d = Wheel diameter (in meters)
$$\text{RPM} = \left( \frac{v}{\pi \times d} \right) \times 60$$


### Calculating torque at angle
>   - m = Total mass (in kg). 
>   - g = Acceleration due to gravity (9.81 m/s2).
>   - θ = Angle of the incline (in degrees).
>   - a = Desired acceleration.
>   - r = Wheel radius (in meters).

$$F_{\text{grade}} = m \times g \times \sin(\theta)$$
$$F_{\text{accel}} = m \times a$$
$$F_{\text{total}} = F_{\text{grade}} + F_{\text{accel}}$$

Finally, calculate the **Torque** ($T$) required at the wheel, and divide it by the number of drive motors you have so they share the load evenly.
$$\text{Total Torque} = F_{\text{total}} \times r$$
$$\text{Torque per Motor} = \frac{\text{Total Torque}}{\text{Number of Motors}}$$

# Shopping

- [Lidar scan](https://www.robotshop.com/products/rplidar-a1m8-360-degree-laser-scanner-development-kit?qd=554fc4f6117cc585bdf40db4f55ceaaa) $103.12
    - 360° Omnidirectional Laser Scan
    - 5.5 - 10Hz Adaptive Scan Frequency
    - Works With SLAMAIg
    - Sample Frequency: 4000 - 8000Hz
    - Distance range:  0.15 - 12m

- [Wheel Motor](https://www.ebay.com/itm/134914396337?_trksid=p2332490.c101875.m1851&itmprp=cksum%3A13491439633776ac242e824e4d7ab2ae3ff2b56f4569%7Cenc%3AAQALAAABQNcuE5wSiaWXUpZtpAuJty4GYCq%252BLEH%252FN8HXnEhWX0xwkDW1uDN51f72s7GsFOUQ9WFGrCI8AiSbyE6tacE%252FxpPzcbI6%252Bfuy9WmqzFcws0MbPFw23SvNPZeUGoIgF95U1D0AwRo52vLx6xq1j%252BFLkBnyS65S38f8WtyCSYN7MN1G5XlOrzZHyfq224bcDU2zNZu8f54H8t23KN3AJE%252BVAvs1PPzmOS4TPkCtkG54k0cr8bvfnarfnDB7HWcxV7gK74UeErz11vbWnxSfG79WvQX0ZcrFGlsWO%252FyDY7LsV7VrDPF5D5D4POww%252BUWwXMWfT09b7d0%252BsBFMSl7GKyrs1yEO6yH8JAIueR%252BcOS9OCOWyl3rfs5oOKaeMpnYHjQeTvowsvoIhjh4k%252BNi5MPAPLrRBLEwB9xHO20gAibjZNaLx%7Campid%3APL_CLK%7Cclp%3A2332490&itmmeta=01KP2A5B0W0P8SGK5QEZYZE4V7) $67.62
    - TODO: find brushless


