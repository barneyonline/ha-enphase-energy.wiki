<img src="images/banners/energy-manager/energy-dashboard.png" alt="Energy dashboard" width="100%">

Use cumulative **energy** (kWh) for totals and **power** (W) for the rate of flow. If you use the core Envoy integration and want to keep its statistics, review [Envoy History Migration](Envoy-History-Migration) before replacing sensors.

## Set up site totals

Open **Energy → Edit dashboard → Electricity** in Home Assistant 2026.12. Choose sensors from [Enphase Cloud](Enphase-Cloud) for the same site.

| Dashboard input | Enphase Cloud sensor |
| --- | --- |
| Grid consumption | Site Grid Import |
| Return to grid | Site Grid Export |
| Solar production | Site Solar Production |
| Combined battery inputs, if using totals | Site Battery Charge and Site Battery Discharge |

For a battery, choose either combined totals or the directional setup below. Adding both as separate systems would count the same battery twice.

## Show where battery energy goes

1. Under **Energy Manager for Enphase → Configure → Features → Device Features**, check **Enable Directional Battery Energy** (on by default). For watt readings, turn on **Enable Directional Battery Power** (off by default).
2. In **Home battery storage**, edit your existing battery or choose **Add battery system**.
3. For **What does your battery measure?**, select **Separately for grid, solar, and home**.
4. Map the four [IQ Battery](IQ-Battery) energy sensors together. If using power, fill in all four power fields too. Home Assistant treats omitted directions as zero.

| Direction | Energy (kWh) | Power (W) |
| --- | --- | --- |
| Charging from the grid | Battery Energy From Grid | Grid to Battery Power |
| Charging from solar | Battery Energy From Solar | Solar to Battery Power |
| Discharging to the home | Battery Energy To Home | Battery to Home Power |
| Discharging to the grid | Battery Energy To Grid | Battery to Grid Power |

<img src="images/energy-battery-v58.jpg" width="520" alt="Separate grid, solar and home measurement selected with IQ Battery charging energy and power inputs for grid and solar">

For **Battery state of charge sensor**, choose **Battery Overall Charge**. Save and check the Energy dashboard after the next reporting interval.

## Check missing or delayed readings

Directional sensors need verified daily Enphase lifetime reports. Energy can be **Unavailable** while history cannot be verified. Power starts as **Unknown** until two comparable observations establish a measurement window. Allow for cloud reporting delays and the five-minute lifetime-energy refresh interval.

During a verified historical correction, energy sensors hold previously reported totals and count net increases. Power can retain the last verified value until a new window is available or the reading expires. **Use 15-minute Power Average** also smooths directional watts. [Live Power](Live-Power) updates site readings independently and does not supply these four directional estimates.
