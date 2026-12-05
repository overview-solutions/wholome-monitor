# Wholome Monitor

Prototype for exploring how a suspended reef Ark could be monitored over time. The scene takes its setting from [Wholome’s Puerto Rico project](https://www.wholome.com/platforms/puerto-rico-y29kq), where two midwater ARKs were deployed in 2021. The 3D viewer illustrates an Ark, a sensor pod, and a proposed tethered telemetry float called **Peek-a-Buoy**. All demo readings and archive dates are simulated.

## Open the demo

Open [Wholome-Reef-Ark.html](Wholome-Reef-Ark.html) in a WebGL-capable browser. The file bundles its rendering library and runs without a build step or internet connection.

- Drag to orbit, and scroll or pinch to zoom.
- The Looking Glass corner window lets the reef scene show through its transparent openings and links to [Overview Solutions](https://overview.solutions/).
- Select **Run float cycle** to see the proposed surfacing and recovery sequence.
- The readings panel shows fish, reef, and water layers. Select a lane or a measurement marker to change which metric the timelines show.
- The deployment timeline runs from the simulated March 15, 2025 installation through today in Puerto Rico. Select a date to inspect the adjacent daily timeline. The timelines show fish taxa, live coral cover, and dissolved oxygen as colored lines on separate scales. On wide screens they sit beside the readings. Fish, reef, and lab layers show the latest sample available at that time. Oxygen and temperature show the selected hour. Gaps indicate missed observations. The scene lighting follows the selected date and Puerto Rico hour using an approximate solar elevation and simulated cloud cover. Select an event under the deployment timeline to preview a simulated algae bloom, sediment plume, oil spill, or storm. Phytoplankton counts and chlorophyll-a represent simulated periodic lab samples.

The buoy, camera, and sampling workflows are design concepts. The viewer has no live instrument connection.

## Research

See the [research notes](docs/README.md) for how the demo’s fish, reef cover, and water views relate to Wholome’s field monitoring. Start with the [Wholome homepage](https://www.wholome.com/) for the restoration program and the [publications index](https://www.wholome.com/publications) for its research.

The viewer bundles Three.js r160 under the MIT license. See [Third-party licenses](THIRD-PARTY-LICENSES.txt).

The Overview Solutions mark is company branding and is excluded from the repository’s MIT license.
