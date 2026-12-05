# Wholome Monitor

Prototype for exploring how a suspended reef Ark could be monitored over time. The scene takes its setting from [Wholome’s Puerto Rico project](https://www.wholome.com/platforms/puerto-rico-y29kq), where two midwater ARKs were deployed in 2021. The 3D viewer illustrates an Ark, a sensor pod, and a proposed tethered telemetry float called **Peek-a-Buoy**. All demo readings and archive dates are simulated.

## Open the demo

Open [Wholome-Reef-Ark.html](Wholome-Reef-Ark.html) in a WebGL-capable browser. The file bundles its rendering library and runs without a build step or internet connection.

- Drag to orbit, and scroll or pinch to zoom.
- The Looking Glass corner window lets the reef scene show through its transparent openings and links to [Overview Solutions](https://overview.solutions/).
- Select **Run float cycle** to see the proposed surfacing and recovery sequence.
- The panel shows deployment and daily timelines for observed fish taxa, live coral cover, and a selectable simulated water series. Choose dissolved oxygen, oxygen saturation, temperature, pH, turbidity, salinity, or the vertical ORP gradient. The demo gradient uses the upper-minus-lower potential across two probes 0.5 m apart. Select a colored legend entry or a scene marker to change the timestamp readout.
- The simulated archive begins on March 15, 2025. Select a date to inspect its daily timeline. Fish and reef growth in the scene follow the selected time. Lighting uses approximate solar elevation and simulated cloud cover. Event buttons jump to the modeled algae bloom, sediment plume, oil spill, or storm.

The buoy, camera, and sampling workflows are design concepts. The viewer has no live instrument connection.

## Research

See the [research notes](docs/README.md) for how the demo’s fish, reef cover, and water views relate to Wholome’s field monitoring. Start with the [Wholome homepage](https://www.wholome.com/) for the restoration program and the [publications index](https://www.wholome.com/publications) for its research.

The viewer bundles Three.js r160 under the MIT license. See [Third-party licenses](THIRD-PARTY-LICENSES.txt).

The Overview Solutions mark is company branding and is excluded from the repository’s MIT license.
