Time of Day control
INBOUND
- input#tod
- HTMLInputElement.value:
  - this.model.tod (0-24)
  - CustomEvent tod
  - model.setMeridianTime
OUTBOUND
model.onMeridianTimeObservable
- controls.setMeridianTime
- bodies.setEarth, cameras.trackOrbitCamera
> trackOrbitCamera outputs events

cameras.trackOrbitCamera
INBOUND
- cameras.orbitCamera.setPosition
OUTBOUND
- cameras.orbitCamera.onViewMatrixChangedObservable





