# AssemblyInertiaCalc

A FreeCAD macro that calculates the total mass, center of mass, and moment of inertia tensor for an assembly by reading per-body `BodyProperties` VarSets.

## How it works

1. Finds the **Assembly** group object in the active document.
2. Locates an **AssemblyProperties** VarSet under the assembly.
3. For each direct child of the assembly, searches recursively for a **BodyProperties** VarSet containing a **Mass** property.
4. Reads each body's mass (converted to kg), computes its global center of mass using the assembly placement chain, and extracts its geometric inertia matrix.
5. Computes:
   - Total assembly mass
   - Overall center of mass (CoM) in mm
   - Moment of inertia tensor (Ixx, Iyy, Izz, Ixy, Ixz, Iyz) in kg·mm² about the assembly CoM using the parallel axis theorem.
6. Writes all results as plain `App::PropertyFloat` properties into the AssemblyProperties VarSet.

## Properties written to AssemblyProperties

| Property | Unit | Description |
|---|---|---|
| `AssemblyMass_kg` | kg | Total mass |
| `CoM_X_mm`, `CoM_Y_mm`, `CoM_Z_mm` | mm | Center of mass coordinates |
| `Ixx_kg_mm2`, `Iyy_kg_mm2`, `Izz_kg_mm2` | kg·mm² | Moments of inertia about CoM |
| `Ixy_kg_mm2`, `Ixz_kg_mm2`, `Iyz_kg_mm2` | kg·mm² | Products of inertia about CoM |

## Usage

1. Open your assembly document in FreeCAD.
2. Ensure an **Assembly** group exists containing your parts.
3. Ensure each part's body has a **BodyProperties** VarSet with a **Mass** property.
4. Ensure an **AssemblyProperties** VarSet exists under the Assembly group.
5. Run the macro from the Macro menu or the Python console.

## Requirements

- FreeCAD 0.19 or later.
- Assembly structure using the standard **Group** or **App::Link** containers with `getGlobalPlacement` / `getGlobalTransform` support.
- Each body must have a **BodyProperties** VarSet with a **Mass** property set in FreeCAD's unit system (automatically converted to kg).
