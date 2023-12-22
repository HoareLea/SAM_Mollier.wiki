Enthalpy:

1. For Humidity Ratio Greater Than Saturation Humidity Ratio and Dry Bulb Temperature Greater Than 0 (Liquid Fog Scenario):

$$ \text{result} = c_{\text{air}} \cdot T_{\text{db}} + W_{\text{sat}} \cdot (L_{\text{vap}} + c_{\text{vap}} \cdot T_{\text{db}}) + (W - W_{\text{sat}}) \cdot c_{\text{water}} \cdot T_{\text{db}} $$

$$
\begin{aligned}
&\text{Where:} \\
&c_{\text{air}} = \text{Specific heat of air} \\
&c_{\text{air}} = \text{Specific heat of air (J/kg\cdot K)} \\
&T_{\text{db}} = \text{Dry bulb temperature} \\
&W_{\text{sat}} = \text{Saturation humidity ratio} \\
&L_{\text{vap}} = \text{Latent heat of vaporization} \\
&c_{\text{vap}} = \text{Specific heat of water vapor} \\
&W = \text{Humidity ratio} \\
&c_{\text{water}} = \text{Specific heat of water}
\end{aligned}
$$

2. For Humidity Ratio Greater Than Saturation Humidity Ratio and Dry Bulb Temperature Less Than or Equal to 0 (Ice Fog Scenario):

$$ \text{result} = c_{\text{air}} \cdot T_{\text{db}} + W_{\text{sat}} \cdot (L_{\text{vap}} + c_{\text{vap}} \cdot T_{\text{db}}) + (W - W_{\text{sat}}) \cdot (-L_{\text{melt}} + c_{\text{ice}} \cdot T_{\text{db}}) $$
$$
\begin{aligned}
&\text{Where:} \\
&L_{\text{melt}} = \text{Latent heat of melting} \\
&c_{\text{ice}} = \text{Specific heat of ice}
\end{aligned}
$$ 

3. For Humidity Ratio Less Than or Equal to Saturation Humidity Ratio (Moist Air Scenario):

$$ \text{result} = c_{\text{air}} \cdot T_{\text{db}} + W \cdot (L_{\text{vap}} + c_{\text{vap}} \cdot T_{\text{db}}) $$

