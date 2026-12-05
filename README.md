# Wholome Monitor

Prototype for exploring how a suspended reef Ark could be monitored over time. The scene takes its setting from [Wholome’s Puerto Rico project](https://www.wholome.com/platforms/puerto-rico-y29kq), where two midwater ARKs were deployed in 2021. The 3D viewer illustrates an Ark, a sensor pod, and a proposed tethered telemetry float called **Peek-a-Buoy**. All demo readings and archive dates are simulated.

## Open the demo

Open [Wholome-Reef-Ark.html](Wholome-Reef-Ark.html) in a WebGL-capable browser. The file bundles its rendering library and runs without a build step or internet connection.

- Drag to orbit, and scroll or pinch to zoom.
- The Looking Glass corner window lets the reef scene show through its transparent openings and links to [Overview Solutions](https://overview.solutions/).
- Select **Run float cycle** to see the proposed surfacing and recovery sequence.
- The panel shows deployment and daily timelines for observed fish taxa, live coral cover, and seven simultaneous simulated water series: dissolved oxygen, oxygen saturation, temperature, pH, turbidity, salinity, and the vertical ORP gradient. The demo gradient uses the upper-minus-lower potential across two probes 0.5 m apart. Traces share the chart height, with each series scaled to its own range. Hover a trace to see the nearest plotted value in its original units. The deployment chart uses trailing seven-day averages of available daily means for fish and water, and shows reef cover at its weekly survey cadence. The daily chart shows the original time-of-day samples. Select a legend entry or a scene marker to change the timestamp readout.
- The simulated archive begins on March 15, 2026. Select a date to inspect its daily timeline. Fish and reef growth in the scene follow the selected time. Lighting uses approximate solar elevation and simulated cloud cover. Event buttons jump to the modeled algae bloom, sediment plume, oil spill, or storm.

The timeline includes an illustrative El Niño scenario through March 2027, with warmer water, slightly lower dissolved oxygen, and reduced background cloud cover. The scenario is informed by the [NOAA CPC ENSO outlook](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso_advisory/ensodisc.shtml) and [Puerto Rico regional outlook](https://www.drought.gov/drought-status-updates/drought-update-puerto-rico-and-us-virgin-islands-2026-07-23). The changes are demo assumptions for Vieques. The regional outlook does not provide site-specific water measurements or predict the demo events.

The buoy, camera, and sampling workflows are design concepts. The viewer has no live instrument connection.

## Research

See the [research notes](docs/README.md) for how the demo’s fish, reef cover, and water views relate to Wholome’s field monitoring. Start with the [Wholome homepage](https://www.wholome.com/) for the restoration program and the [publications index](https://www.wholome.com/publications) for its research.

The viewer bundles Three.js r160 under the MIT license. See [Third-party licenses](THIRD-PARTY-LICENSES.txt).

The Overview Solutions mark is company branding and is excluded from the repository’s MIT license.
