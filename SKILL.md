---
name: star-ccm
description: "STAR-CCM+ CFD simulation macro writing and analysis. Covers the full simulation workflow from geometry import through physics model selection (steady/transient, laminar/turbulent, single-phase/VOF multiphase, incompressible/compressible), motion modeling (MRF rotating reference frame, sliding mesh, DFBI 6-DOF rigid body, overset mesh interfaces), Eulerian multiphase with VOF waves (flat, Stokes, field-function initial conditions), boundary condition setup (velocity inlet, pressure outlet, symmetry, wall sliding, wave-function BCs), solver configuration (steady linear ramps, implicit unsteady with time step selection, AMG tolerance, stopping criteria), automated mesh generation (trimmer, surface remesher, volumetric refinement, mesh alignment and transformation), monitoring and reports (area-averaged, moment, DFBI translation/rotation, plots with physical-time X-axis), post-processing scenes (scalar/vector displayers, camera control, animation output), and utility patterns (unit handling, coordinate systems, plane sections, iso-surfaces). Based on real macros from STAR-CCM+ 21.02.007 covering blower MRF, sliding-mesh transient, DFBI boat with waves, and overset lifeboat entry. Trigger whenever the user: opens or edits .java macro files from STAR-CCM+, asks any question about CFD or STAR-CCM+ simulation setup or workflow, mentions physics models or boundary conditions in a simulation context, needs to write, understand, debug, or modify a STAR-CCM+ macro, requests help with meshing or solver settings, or asks about motion, multiphase, or wave modeling — even if they don't name the software explicitly, use this skill when CFD or simulation macro work is involved."
metadata:
  version: "1.0.0"
  source: "Derived from four real simulation macros: steady MRF blower (star1), transient sliding mesh (star2), DFBI boat with VOF waves (star3), and overset mesh lifeboat entry (star4) — all from STAR-CCM+ 21.02.007"
---

# STAR-CCM+ CFD Simulation Skill

Comprehensive guide for writing, reading, and modifying STAR-CCM+ simulation macros (Java). Covers the full CFD workflow from geometry import to post-processing.

## Macro Structure

Every STAR-CCM+ macro follows this pattern:

```java
package macro;
import java.util.*;
import star.common.*;
// ... other imports

public class MacroName extends StarMacro {
  @Override
  public void execute() {
    execute0();  // typically: import + physics
    execute1();  // typically: regions + motion
    // ...
  }

  private void execute0() {
    Simulation simulation_0 = getActiveSimulation();
    // ... setup code ...
    simulation_0.saveState("C:\\path\\to\\file.sim", false);
  }
}
```

Key conventions:
- Every `executeN()` method gets `Simulation` via `getActiveSimulation()`
- Each sub-step typically ends with `simulation_0.saveState(...)`
- Chinese strings in recorded macros are Unicode-escaped (e.g., `旋转` = "旋转")
- Object names are localized in the UI language used during recording

---

## 1. Physics Model Selection

### 1.1 Enabling/Disabling Models

Models are enabled via `physicsContinuum_0.enable(ModelClass.class)` and disabled via `physicsContinuum_0.disable(...)`. Order matters — some models depend on others.

### 1.2 Common Physics Model Combinations

**Steady-state, single-phase, incompressible, turbulent (star1):**
```java
physicsContinuum_0.enable(SteadyModel.class);
physicsContinuum_0.enable(ThreeDimensionalModel.class);
physicsContinuum_0.enable(SingleComponentGasModel.class);
physicsContinuum_0.enable(SegregatedFlowModel.class);
physicsContinuum_0.enable(ConstantDensityModel.class);
physicsContinuum_0.enable(TurbulentModel.class);
physicsContinuum_0.enable(RansTurbulenceModel.class);
physicsContinuum_0.enable(KEpsilonTurbulence.class);
physicsContinuum_0.enable(RkeTwoLayerTurbModel.class);
physicsContinuum_0.enable(KeTwoLayerAllYplusWallTreatment.class);
```

**Transient version (switch from steady):**
```java
physicsContinuum_0.disableModel(steadyModel);
physicsContinuum_0.enable(ImplicitUnsteadyModel.class);
```

**VOF multiphase, transient (star3, star4):**
```java
physicsContinuum_0.enable(ImplicitUnsteadyModel.class);
physicsContinuum_0.enable(EulerianMultiPhaseModel.class);
physicsContinuum_0.enable(SegregatedVofModel.class);
physicsContinuum_0.enable(SegregatedVolumeFluxBasedFlowModel.class);
physicsContinuum_0.enable(VofWaveModel.class);
physicsContinuum_0.enable(GravityModel.class);
// For turbulent VOF (star3):
physicsContinuum_0.enable(TurbulentModel.class);
physicsContinuum_0.enable(RansTurbulenceModel.class);
physicsContinuum_0.enable(RkeTwoLayerTurbModel.class);
// OR for laminar VOF (star4):
physicsContinuum_0.enable(LaminarModel.class);
```

### 1.3 Physics Model Decision Tree

```
Simulation Type
├── Steady or Transient?
│   ├── Steady → SteadyModel
│   └── Transient → ImplicitUnsteadyModel
├── Flow regime?
│   ├── Incompressible → SegregatedFlow + ConstantDensity
│   └── Compressible → CoupledFlow + IdealGas
├── Turbulence?
│   ├── Yes → Turbulent + RansTurbulence + RkeTwoLayerTurb + KeTwoLayerAllYplusWallTreatment
│   └── No → LaminarModel
├── Multiphase?
│   ├── Single-phase gas → SingleComponentGasModel
│   └── VOF (water+air) → EulerianMultiPhase + SegregatedVof + SegregatedVolumeFluxBasedFlow
└── Special physics?
    ├── Waves → VofWaveModel + GravityModel
    ├── Heat transfer → CoupledEnergy
    └── Cavitation → CavitationModel
```

---

## 2. Motion Modeling

### 2.1 Approach Comparison

| Approach | Java Class | When to Use | Macro Example |
|---|---|---|---|
| **MRF** (Moving Reference Frame) | `UserRotatingReferenceFrame` | Steady-state rotating machinery | star1 |
| **Sliding Mesh** | `RotatingMotion` | Transient rotating machinery, blade passing | star2 |
| **DFBI** (6-DOF Rigid Body) | `SixDofMotion` | Free body response to fluid forces | star3, star4 |
| **Overset Mesh** | `OversetMeshInterface` | Large-amplitude motion, complex body movement | star4 |

### 2.2 MRF Setup (star1 pattern)

```java
// Create rotating reference frame
UserRotatingReferenceFrame rf =
  simulation.get(ReferenceFrameManager.class)
    .createReferenceFrame(UserRotatingReferenceFrame.class, "旋转");

Units rpm = simulation.getUnitsManager().getObject("rpm");
rf.getRotationRate().setValueAndUnits(2000.0, rpm);

// Assign to region
Region region = simulation.getRegionManager().getRegion("Rotating");
MotionSpecification motionSpec = region.getValues().get(MotionSpecification.class);
motionSpec.setReferenceFrame(rf);
```

### 2.3 Sliding Mesh (star2 pattern)

```java
// Create rotating motion (mesh actually rotates)
RotatingMotion motion =
  simulation.get(MotionManager.class)
    .createMotion(RotatingMotion.class, "旋转");

RotationRate rate = (RotationRate) motion.getRotationSpecification();
rate.getRotationRate().setValueAndUnits(2000.0, rpm);

// Assign motion to region
MotionSpecification motionSpec = region.getValues().get(MotionSpecification.class);
motionSpec.setMotion(motion);
```

### 2.4 DFBI Setup (star3/star4 pattern)

```java
// Create 6-DOF motion
SixDofMotion sixDof =
  simulation.get(MotionManager.class)
    .createMotion(SixDofMotion.class, "DFBI 旋转和平移");

// Assign to region
MotionSpecification motionSpec = region.getValues().get(MotionSpecification.class);
motionSpec.setMotion(sixDof);

// Create body
ContinuumBody body =
  simulation.get(BodyManager.class).createContinuumBody(true);

body.setPresentationName("boat");
body.getBodySurface().setObjects(boundaryHull);

// Body properties
BodyProperties props = body.getBodyProperties();
props.getMass().setValueAndUnits(10000.0, kg);          // mass
props.getReleaseTime().setValueAndUnits(0.5, seconds);  // hold before release

// Moment of inertia
MomentOfInertia moi = (MomentOfInertia) body.getInitialValueManager().getObject("惯性矩");
moi.getDiagonalComponents().setComponentsAndUnits(Ixx, Iyy, Izz, kgm2);
moi.setUseCenterOfMass(true);

// Center of mass
CenterOfMass com = (CenterOfMass) body.getInitialValueManager().getObject("质心");
com.getPosition().setCoordinate(m, m, m, new DoubleVector(new double[] {x, y, z}));

// Initial velocity
Velocity vel = (Velocity) body.getInitialValueManager().getObject("速度");
vel.getValue().setComponentsAndUnits(vx, vy, vz, mps);

// Release degrees of freedom
BodyFreeMotion freeMotion = (BodyFreeMotion) body.getMotionType();
freeMotion.setFreeTranslationX(true);   // surge
freeMotion.setFreeTranslationZ(true);   // heave
freeMotion.setFreeRotationY(true);      // pitch
```

### 2.5 Overset Mesh Setup (star4 pattern)

Overset mesh requires TWO regions: a stationary background and a moving overset region.

```java
// Step 1: Set overset boundary type on the overset region
Boundary bnd = oversetRegion.getBoundaryManager().getBoundary("Boundaries");
OversetMeshBoundary omb =
  simulation.get(ConditionTypeManager.class).get(OversetMeshBoundary.class);
bnd.setBoundaryType(omb);

// Step 2: Create overset interface between the two regions
OversetMeshInterface omi =
  simulation.get(ConditionTypeManager.class).get(OversetMeshInterface.class);
simulation.getInterfaceManager()
  .createIndirectRegionInterface(backgroundRegion, oversetRegion, "重叠网格", omi);
```

---

## 3. Multiphase (VOF) Setup

### 3.1 Creating Phases

```java
PhysicsContinuum phys = simulation.getContinuumManager().getContinuum("Physics 1");
EulerianMultiPhaseModel multiphase =
  phys.getModelManager().getModel(EulerianMultiPhaseModel.class);

// Water phase
EulerianPhase water = multiphase.createPhase();
water.setPresentationName("water");
water.enable(SinglePhaseLiquidModel.class);
water.enable(ConstantDensityModel.class);

// Air phase
EulerianPhase air = multiphase.createPhase();
air.setPresentationName("air");
air.enable(SinglePhaseGasModel.class);
air.enable(ConstantDensityModel.class);
```

### 3.2 Wave Setup

**Flat wave (calm water) — star4:**
```java
VofWaveModel waveModel = phys.getModelManager().getModel(VofWaveModel.class);
FlatVofWave flatWave =
  waveModel.getVofWaveManager().createVofWave(FlatVofWave.class, "静水 VOF 波");
flatWave.getPointOnLevel().setComponentsAndUnits(0.0, 0.0, -30.0, meters);
flatWave.setPresentationName("flat water");
```

**5th-order Stokes wave — star3:**
```java
FifthOrderVofWave wave =
  waveModel.getVofWaveManager().createVofWave(FifthOrderVofWave.class, "五阶 VOF 波");
wave.getWind().setComponentsAndUnits(2.5, 0.0, 0.0, mps);       // wind velocity
wave.getCurrent().setComponentsAndUnits(2.5, 0.0, 0.0, mps);     // current velocity
wave.getWaveHeight().setValueAndUnits(0.2, meters);              // wave height
wave.getWaterDepth().setValueAndUnits(10.0, meters);             // water depth
wave.getSpecificationOption().setSelected(WAVE_LENGTH_SPECIFIED);
wave.getVofWaveSpecification().getWaveLength().setValueAndUnits(6.0, meters);
```

### 3.3 Wave Initial Conditions

All wave types require setting initial conditions to wave field functions:

```java
// Volume fraction
VolumeFractionProfile vfProfile = phys.getInitialConditions().get(VolumeFractionProfile.class);
vfProfile.setMethod(CompositeArrayProfileMethod.class);
// Profile[0] → VolumeFractionHeavyFluidWave0
// Profile[1] → VolumeFractionLightFluidWave0

// Velocity
VelocityProfile velProfile = phys.getInitialConditions().get(VelocityProfile.class);
velProfile.setMethod(FunctionVectorProfileMethod.class);
velProfile.getMethod(FunctionVectorProfileMethod.class)
    .setFieldFunction(simulation.getFieldFunctionManager().getFunction("VelocityWave0"));

// Pressure
InitialPressureProfile pProfile = phys.getInitialConditions().get(InitialPressureProfile.class);
pProfile.setMethod(FunctionScalarProfileMethod.class);
pProfile.getMethod(FunctionScalarProfileMethod.class)
    .setFieldFunction(simulation.getFieldFunctionManager().getFunction("HydrostaticPressureWave0"));
```

---

## 4. Boundary Conditions

### 4.1 Setting Boundary Types

```java
Region region = simulation.getRegionManager().getRegion("Background");

Boundary inletBnd = region.getBoundaryManager().getBoundary("Inlet");
inletBnd.setBoundaryType(simulation.get(ConditionTypeManager.class).get(InletBoundary.class));

Boundary outletBnd = region.getBoundaryManager().getBoundary("Outlet");
outletBnd.setBoundaryType(simulation.get(ConditionTypeManager.class).get(PressureBoundary.class));

Boundary symBnd = region.getBoundaryManager().getBoundary("Symmetry");
symBnd.setBoundaryType(simulation.get(ConditionTypeManager.class).get(SymmetryBoundary.class));
```

### 4.2 Setting Boundary Values

**Velocity inlet (constant):**
```java
VelocityMagnitudeProfile velProfile = boundary.getValues().get(VelocityMagnitudeProfile.class);
velProfile.getMethod(ConstantScalarProfileMethod.class)
    .getQuantity().setValueAndUnits(5.0, mps);
```

**Velocity inlet (wave function):**
```java
boundary.getConditions().get(InletVelocityOption.class)
    .setSelected(InletVelocityOption.Type.COMPONENTS);
VelocityProfile velProfile = boundary.getValues().get(VelocityProfile.class);
velProfile.setMethod(FunctionVectorProfileMethod.class);
velProfile.getMethod(FunctionVectorProfileMethod.class)
    .setFieldFunction(simulation.getFieldFunctionManager().getFunction("VelocityWave0"));
```

**Pressure outlet (hydrostatic wave):**
```java
StaticPressureProfile pProfile = boundary.getValues().get(StaticPressureProfile.class);
pProfile.setMethod(FunctionScalarProfileMethod.class);
pProfile.getMethod(FunctionScalarProfileMethod.class)
    .setFieldFunction(simulation.getFieldFunctionManager().getFunction("HydrostaticPressureWave0"));
```

**Volume fraction at boundary:**
```java
VolumeFractionProfile vfProfile = boundary.getValues().get(VolumeFractionProfile.class);
vfProfile.setMethod(ConstantArrayProfileMethod.class);
vfProfile.getMethod(ConstantArrayProfileMethod.class)
    .getQuantity().setArray(new DoubleVector(new double[] {1.0, 0.0}));  // pure water
// [1.0, 0.0] = pure water, [0.0, 1.0] = pure air
```

**Rotating wall (sliding):**
```java
boundary.getConditions().get(WallSlidingOption.class)
    .setSelected(WallSlidingOption.Type.ROTATION_RATE);
WallRelativeRotationProfile rotProfile = boundary.getValues().get(WallRelativeRotationProfile.class);
rotProfile.getMethod(ConstantScalarProfileMethod.class)
    .getQuantity().setValueAndUnits(2000.0, rpm);
```

---

## 5. Turbulence Initial Conditions

```java
// Set turbulence specification type
phys.getInitialConditions().get(KeTurbSpecOption.class)
    .setSelected(KeTurbSpecOption.Type.K_EPSILON);

// Turbulent kinetic energy
TurbulentKineticEnergyProfile kProfile =
  phys.getInitialConditions().get(TurbulentKineticEnergyProfile.class);
kProfile.getMethod(ConstantScalarProfileMethod.class)
    .getQuantity().setValueAndUnits(1.5, J_per_kg);

// Turbulent dissipation rate
TurbulentDissipationRateProfile epsProfile =
  phys.getInitialConditions().get(TurbulentDissipationRateProfile.class);
epsProfile.getMethod(ConstantScalarProfileMethod.class)
    .getQuantity().setValueAndUnits(150.0, m2_per_s3);
```

---

## 6. Solver Configuration

### 6.1 Steady-State Solver (star1)

```java
SegregatedFlowSolver flowSolver =
  (SegregatedFlowSolver) simulation.getSolverManager().getSolver(SegregatedFlowSolver.class);

// Velocity solver with linear ramp
VelocitySolver velSolver = flowSolver.getVelocitySolver();
velSolver.getRampCalculatorManager().getRampCalculatorOption()
    .setSelected(RampCalculatorOption.Type.LINEAR_RAMP);
LinearRampCalculator velRamp =
  (LinearRampCalculator) velSolver.getRampCalculatorManager().getCalculator();
velRamp.getEndIterationValue().getQuantity().setValue(200.0);
velRamp.getInitialRampValueQuantity().setValueAndUnits(0.5, dimensionless);

// Pressure solver with linear ramp
PressureSolver pSolver = flowSolver.getPressureSolver();
pSolver.getRampCalculatorManager().getRampCalculatorOption()
    .setSelected(RampCalculatorOption.Type.LINEAR_RAMP);
LinearRampCalculator pRamp =
  (LinearRampCalculator) pSolver.getRampCalculatorManager().getCalculator();
pRamp.getEndIterationValue().getQuantity().setValue(200.0);
pRamp.getInitialRampValueQuantity().setValueAndUnits(0.2, dimensionless);

// AMG solver tolerance
pSolver.getAMGLinearSolver().setConvergeTol(0.05);

// Stopping criterion
StepStoppingCriterion stopCriterion =
  (StepStoppingCriterion) simulation.getSolverStoppingCriterionManager()
      .getSolverStoppingCriterion("Maximum Steps");
stopCriterion.getMaximumNumberStepsObject().getQuantity().setValue(600.0);
```

### 6.2 Transient Solver (star2/star3/star4)

```java
ImplicitUnsteadySolver unsteadySolver =
  (ImplicitUnsteadySolver) simulation.getSolverManager()
      .getSolver(ImplicitUnsteadySolver.class);

// Time step
unsteadySolver.getTimeStep().setValueAndUnits(0.0025, seconds);

// Time discretization (optional, default is 1st order)
unsteadySolver.getTimeDiscretizationOption()
    .setSelected(TimeDiscretizationOption.Type.SECOND_ORDER);

// Max inner iterations per time step
InnerIterationStoppingCriterion innerStop =
  (InnerIterationStoppingCriterion) simulation.getSolverStoppingCriterionManager()
      .getSolverStoppingCriterion("Maximum Inner Iterations");
innerStop.getMaxIterations().getQuantity().setValue(7.0);

// Max physical time
PhysicalTimeStoppingCriterion physTimeStop =
  (PhysicalTimeStoppingCriterion) simulation.getSolverStoppingCriterionManager()
      .getSolverStoppingCriterion("Maximum Physical Time");
physTimeStop.getMaximumTime().setValueAndUnits(2.0, seconds);

// Disable step-based stopping (use physical time instead)
StepStoppingCriterion stepStop =
  (StepStoppingCriterion) simulation.getSolverStoppingCriterionManager()
      .getSolverStoppingCriterion("Maximum Steps");
stepStop.setIsUsed(false);
```

### 6.3 Transient Solver Parameter Guidelines

| Application | Typical Δt | Inner Iterations | Physical Reason |
|---|---|---|---|
| Rotating machinery (2000 rpm) | 8.33×10⁻⁵ s | 5-10 | ~1° rotation per step |
| Ship/boat motions | 0.01 s | 5-10 | Wave period resolution |
| Lifeboat water entry | 0.0025 s | 5-10 | High-speed impact |

---

## 7. Mesh Generation

### 7.1 Importing Mesh

```java
// Import .ccm mesh file
simulation.getImportManager()
    .importMeshFiles(new StringVector(new String[] {
        resolvePath("path/to/mesh.ccm")
    }), NeoProperty.fromString("{'FileOptions': [{'Sequence': 57}]}"));

// Import CAD part
simulation.get(PartImportManager.class)
    .importCadPart2(resolvePath("path/to/geometry.x_b"),
        "SharpEdges", 30.0, 2, true, 1.0E-5, true,
        false, false, false, true, true, false, false, false,
        CadImportUtilities.SimplifyAssemblyNameRetentionOption.IMMEDIATE_ASSEMBLY_NAME);
```

### 7.2 Creating Regions from Parts

```java
simulation.getRegionManager().newRegionsFromParts(
    new ArrayList<>(Arrays.asList(cadPart1, cadPart2)),
    "OneRegionPerPart", null,
    "OneBoundaryPerPartSurface", null,
    RegionManager.CreateInterfaceMode.NONE,
    "OneEdgeBoundaryPerPart", null);
```

### 7.3 AutoMesh with Trimmer (star4 pattern)

```java
// Create auto mesh operation
AutoMeshOperation meshOp =
  simulation.get(MeshOperationManager.class)
      .createAutoMeshOperation(
          new StringVector(new String[] {
              "star.resurfacer.ResurfacerAutoMesher",
              "star.trimmer.TrimmerAutoMesher"
          }),
          new ArrayList<>(Arrays.asList(cadPart)));

meshOp.setPresentationName("background");

// Base size
meshOp.getDefaultValues().get(BaseSize.class).setValueAndUnits(5.0, meters);

// Growth rate
PartsSimpleTemplateGrowthRate growth =
  meshOp.getDefaultValues().get(PartsSimpleTemplateGrowthRate.class);
growth.getGrowthRateOption().setSelected(PartsGrowthRateOption.Type.SLOW);

// Volume refinement zone
VolumeCustomMeshControl volCtrl = meshOp.getCustomMeshControls().createVolumeControl();
volCtrl.setPresentationName("refinement_zone");
volCtrl.getGeometryObjects().setObjects(blockPart);
VolumeControlSize sizeCtrl = volCtrl.getCustomValues().get(VolumeControlSize.class);
sizeCtrl.getRelativeSizeScalar().setValueAndUnits(25.0, dimensionless);  // % of base

// Trimmer alignment
TrimmerAutoMesher trimmer =
  (TrimmerAutoMesher) meshOp.getMeshers().getObject("切割体网格单元生成器");
trimmer.setDoMeshAlignment(true);
meshOp.getDefaultValues().get(MeshAlignmentLocation.class)
    .getLocation().setComponentsAndUnits(-125.0, 0.0, 0.0, meters);

// Generate volume mesh
simulation.get(MeshPipelineController.class).generateVolumeMesh();
```

### 7.4 Mesh Transformation

```java
// Translate mesh
simulation.getRepresentationManager().translateMesh(
    regions, new DoubleVector(new double[] {dx, dy, dz}), unitsList, coordSystem);

// Rotate mesh
simulation.getRepresentationManager().rotateMesh(
    regions, new DoubleVector(new double[] {0.0, 1.0, 0.0}),  // Y-axis
    unitsList, angleInRadians, coordSystem);
```

---

## 8. Monitoring and Reports

### 8.1 Creating Reports

**Area-averaged report (inlet pressure):**
```java
AreaAverageReport report =
  simulation.getReportManager().create("star.base.report.AreaAverageReport");
report.setPresentationName("area average inlet pressure");
report.setFieldFunction(simulation.getFieldFunctionManager().getFunction("Pressure"));
report.getParts().setObjects(inletBoundary);
```

**Moment report (torque on blades):**
```java
MomentReport moment =
  simulation.getReportManager().create("star.flow.MomentReport");
moment.getParts().setObjects(bladeBoundary);
```

**DFBI translation report (heave/z-motion):**
```java
TranslationReport trans =
  simulation.getReportManager().create("star.sixdof.TranslationReport");
trans.setPresentationName("z motion");
trans.getDirection().setComponentsAndUnits(0.0, 0.0, 1.0, dimensionless);
```

**DFBI angle report (pitch):**
```java
AngleReport angle =
  simulation.getReportManager().create("star.sixdof.AngleReport");
angle.setPresentationName("y rotation");
angle.getAngleReportOption().setSelected(AngleReportOption.Type.ROTATION_Y_AXIS);
```

### 8.2 Creating Monitors and Plots

```java
// Create monitor + plot from report
simulation.getMonitorManager().createMonitors(
    new ArrayList<>(Arrays.asList(report)),
    new PlotCreationInfo(PlotCreationInfo.CreatePlotChoice.SINGLE_PLOT, " 绘图"));

// Open plot interactively
Cartesian2DPlot plot =
  (Cartesian2DPlot) simulation.getPlotManager().getPlot("report_name Monitor 绘图");
plot.openInteractive();

// Set update frequency
ReportMonitor monitor =
  (ReportMonitor) simulation.getMonitorManager().getMonitor("report_name Monitor");
monitor.getStarUpdateStageable().getStarUpdate()
    .getUpdateModeOption().setSelected(StarUpdateModeOption.Type.TIMESTEP);
// Options: ITERATION (every iteration) or TIMESTEP (every time step)

// Set X-axis to physical time (transient)
PhysicalTimeMonitor physTimeMonitor =
  (PhysicalTimeMonitor) simulation.getMonitorManager().getMonitor("Physical Time");
plot.setXAxisMonitor(physTimeMonitor);
```

---

## 9. Scenes and Visualization

### 9.1 Creating Scenes

```java
// Geometry scene
simulation.getSceneManager().createGeometryScene("几何场景", "轮廓", "表面", 1, null);

// Mesh scene
simulation.getSceneManager().createGeometryScene("网格场景", "轮廓", "网格", 3, null);

// Scalar scene
simulation.getSceneManager().createScalarScene("标量场景", "轮廓", "标量", null);

// Vector scene
simulation.getSceneManager().createVectorScene("矢量场景", "轮廓", "矢量", null);
```

### 9.2 Configuring Displayers

```java
Scene scene = simulation.getSceneManager().getScene("scene_name");

// Scalar displayer
ScalarDisplayer scalarDisp =
  (ScalarDisplayer) scene.getDisplayerManager().getObject("标量 1");
scalarDisp.getInputParts().setObjects(parts);  // parts to display
scalarDisp.getScalarDisplayQuantity()
    .setFieldFunction(simulation.getFieldFunctionManager().getFunction("Pressure"));
scalarDisp.setFillMode(ScalarFillMode.NODE_FILLED);

// Vector displayer
VectorDisplayer vectorDisp =
  (VectorDisplayer) scene.getDisplayerManager().getObject("矢量 1");
vectorDisp.getInputParts().setObjects(planeSection);

// DFBI body displayer (for 6-DOF bodies)
DfbiDisplayer dfbiDisp =
  (DfbiDisplayer) scene.getDisplayerManager().createDfbiDisplayer("DFBI");
dfbiDisp.getInputParts().setObjects(continuumBody);
dfbiDisp.setOpacity(0.5);
```

### 9.3 View/Camera Control

```java
scene.setViewOrientation(
    new DoubleVector(new double[] {0.0, -1.0, 0.0}),  // view direction
    new DoubleVector(new double[] {0.0, 0.0, 1.0})    // up vector
);

scene.getCurrentView().setInput(
    position,   // camera position
    lookAt,     // look-at point
    upVector,   // up vector
    viewAngle,  // field of view
    projectionMode,  // 0=perspective, 1=parallel
    nearPlane   // near clipping plane
);
```

### 9.4 Animation Output

```java
SceneUpdate sceneUpdate = scene.getStarUpdateStageable().getSceneUpdate();
sceneUpdate.getUpdateModeOption().setSelected(StarUpdateModeOption.Type.TIMESTEP);
sceneUpdate.setAnimationFilePath("output_directory");
sceneUpdate.setAnimationFilenameBase("animation_name");
sceneUpdate.setSaveAnimation(true);
sceneUpdate.getHardcopyProperties().setUseAntiAliasing(true);
```

---

## 10. Solution Execution

```java
// Initialize
Solution solution = simulation.getSolution();
solution.initializeSolution();
// Optionally clear previous solution:
solution.clearSolution();

// Run
simulation.getSimulationIterator().run();
// Multiple runs can be chained (typically recorded when user clicks "Run" multiple times)
```

---

## 11. Utility Patterns

### 11.1 Unit Handling

```java
// Get by name
Units rpm = simulation.getUnitsManager().getObject("rpm");
Units mps = simulation.getUnitsManager().getObject("m/s");
Units meters = simulation.getUnitsManager().getObject("m");
Units seconds = simulation.getUnitsManager().getObject("s");
Units kg = simulation.getUnitsManager().getObject("kg");
Units kgm2 = simulation.getUnitsManager().getObject("kg-m^2");
Units dimensionless = simulation.getUnitsManager().getObject("");
Units m2ps3 = simulation.getUnitsManager().getObject("m^2/s^3");
Units Jpkg = simulation.getUnitsManager().getObject("J/kg");

// Get preferred units by dimension
Units prefLength = simulation.getUnitsManager()
    .getPreferredUnits(Dimensions.Builder().length(1).build());
Units prefAngle = simulation.getUnitsManager()
    .getPreferredUnits(Dimensions.Builder().angle(1).build());
```

### 11.2 Coordinate Systems

```java
// Lab coordinate system
LabCoordinateSystem labCS = simulation.getCoordinateSystemManager().getLabCoordinateSystem();

// Create local coordinate system
CartesianCoordinateSystem localCS =
  labCS.getLocalCoordinateSystemManager()
      .createLocalCoordinateSystem(CartesianCoordinateSystem.class, "笛卡尔");
localCS.getOrigin().setValue(new DoubleVector(new double[] {-8.22, 0.0, -24.329}));
localCS.getXVector().setComponents(1.0, 0.0, 0.0);
localCS.getXyPlane().setComponents(0.0, 1.0, 0.0);
localCS.setPresentationName("my_coord_system");
```

### 11.3 Plane Section (for vector plots)

```java
PlaneSection plane =
  (PlaneSection) simulation.getPartManager().createImplicitPart(
      new ArrayList<>(),                          // input parts
      new DoubleVector(new double[] {0.0, 0.0, 1.0}),  // normal
      new DoubleVector(new double[] {0.0, 0.0, 0.0}),  // origin
      0, 1,                                        // display mode, representation
      new DoubleVector(new double[] {0.0}),        // offset
      null);
plane.getInputParts().setObjects(region1, region2);
```

### 11.4 Iso-Surface (for free surface)

```java
PrimitiveFieldFunction vofWater =
  simulation.getFieldFunctionManager().getFunction("VolumeFractionwater");

IsoPart isoPart =
  simulation.getPartManager().createIsoPart(
      new ArrayList<>(Arrays.asList(region)), vofWater, null);
isoPart.setMode(IsoMode.ISOVALUE_SINGLE);
isoPart.getSingleIsoValue().getValueQuantity().setValue(0.05);  // VOF=0.05
isoPart.setPresentationName("water surface");
```

---

## 12. Macro Writing Best Practices

### 12.1 Before Recording/Editing

1. **Plan the physics first**: Decide on models before writing code.
2. **Use the GUI to prototype**: Record a macro for the basic structure, then clean it up.
3. **Know your regions and boundaries**: Names are case-sensitive and language-dependent.

### 12.2 Cleaning Up Recorded Macros

Recording produces noise that should be stripped:
- Repeated `saveState` calls — keep only one at the end of each logical step
- Camera `setInput` calls with near-identical values — remove all, keep one `resetCamera`
- Duplicate `setQuery(null)` / `setObjects()` pairs — keep only the final one
- Toggling settings back and forth (e.g., transparency on/off) — keep only the final state
- Creating-then-deleting objects (like the 10 coordinate systems in star4 execute2) — keep only the final one used

### 12.3 Macro Organization

Organize `executeN()` methods by logical phase:

```
execute0() → Import geometry
execute1() → Set physics models
execute2() → Create phases / motion
execute3() → Generate mesh
execute4() → Set boundary conditions and initial conditions
execute5() → Configure solvers
execute6() → Set up reports and monitors
execute7() → Create scenes and post-processing
execute8() → Initialize and run
execute9() → Post-process results
```

### 12.4 Common Pitfalls

- **Wrong model order**: Some models must be enabled before others (e.g., `TurbulentModel` before `RansTurbulenceModel`)
- **Unit mismatch**: Always use the correct unit object; `""` means dimensionless
- **Regional assignment**: MRF uses `setReferenceFrame()`, sliding/DFBI uses `setMotion()`
- **Wave initial conditions**: Must set ALL of VOF, velocity, and pressure profiles to wave functions
- **Overset requires two separate mesh operations**: One for background, one for overset region
- **`execute2()` in star4 is empty**: Some phases may be empty — that's OK
