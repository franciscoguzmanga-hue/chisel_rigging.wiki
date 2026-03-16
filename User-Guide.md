# Workflow
## Logic
Increased speed, fewer errors.  
Most functions are designed to work directly with the viewport selection, prioritizing fast execution over complex tool setup.

## Component structure
All modules share a standard structure, with related objects prefixed by the module name for easier identification in the outliner. Minor variations may exist to accommodate the unique requirements of each module.


<img width="630" height="227" alt="image" src="https://github.com/user-attachments/assets/82f6b281-0002-46f5-a6b3-b52555d37c0c" />

> 💡 **Tip:** Every module could be attached to the main rig using it's root group `[NAME]_module.`  
> 💡 **Tip:** Instead of hunting for joints in the Outliner, use the [NAME]_joint_set to quickly select all influences for a Smooth Bind.

### Hierarchy Breakdown
`[NAME]_module:` The root group. Attach this to your main rig's global or local transforms.  
`[NAME]_visible_grp:` Contains animation controls and interactive elements.  
`[NAME]_hidden_grp:` Houses the internal logic, setup nodes, and static references.  
`[NAME]_sets:` Organizational containers to speed up your workflow:  
`  - [NAME]_control_set:` Quick selection for keyframing, visibility or picker creation.  
`  - [NAME]_joint_set:` Instant selection of all module influences for skinning.  
`  - [NAME]_deformer_set:` Easy acces to deformers in module for edition.  

# Edit Tab
<img width="292" height="682" alt="image" src="https://github.com/user-attachments/assets/7db2ea27-5ef7-4dcc-b6f2-bfab200d51b3" />

## Cleanup

|  |  <img width="268" height="51" alt="image" src="https://github.com/user-attachments/assets/2fc1179f-b900-417b-a92f-09234d747f9a" /> |
| - | - |
| Freeze | 🦺  Safe. Only works on selection. If no selection is done, nothing will be done.
| Clean History | 🦺  Safe. Only works on selection. If no selection is done, nothing will be done.


***
## Alignment
|  | Selection |  <img width="267" height="82" alt="image" src="https://github.com/user-attachments/assets/670cdabe-ae22-46ba-a9ab-82eab85cc694" /> |
|- | -| - |
| **Align Transform** | Reference Object + Target Objects | Align position and rotation of the targets with the reference object. |
| **Move to Surface** | Reference Surface + Target Objects| Move the targets to the closest point of the selected Mesh or Nurb Surface. |
| **Orient to Surface**| Reference Surface + Target Objects | Orient the targets to the normal of the closest point of the selected Mesh or Nurbs  Surface. |

***
## Creation
|  |  <img width="267" height="101" alt="image" src="https://github.com/user-attachments/assets/671872f4-89f0-4e0b-832a-bdd0d8279203" /> |
| - | - |
|Creation mode | - _Selection:_ The creation will be in the exact position of each element in selection. <br/>- _Center:_ The creation will be at the center of the selection.  |
| Selection | Select the reference `Object` (Transform, vertex, CVs).
| Create | Press one of the options to create: **Locator, Joint, Group.**

***
## Hierarchy

|  |  <img width="267" height="51" alt="image" src="https://github.com/user-attachments/assets/a417d211-82e4-4ab8-b23c-ff5633ae1e66" />  |
| - | - |
| Summary | 1. Select `Objects` in order to build hierarchy. The first selected `Object` will be the root of the chain. <br/> 2. Press **Build Hierarchy** button. |

***
## Zero Out
|  |  <img width="267" height="61" alt="image" src="https://github.com/user-attachments/assets/fe883b6d-3131-40ae-ab1e-8353700b5ecd" /> | 
| - | - |
| Zero Out | Create a group to zero out selection transformations, preserving hierarchy.
| Groups | ☑️ **Root:** Creates a group called root to zero out. <br/> ☑️ **Offset:** Creates a group called offset to zero out. <br/> 🟢  When both are selected, it creates both, with offset inside root.
|Move Offset | Move the offset of the current selection to zero out. <br/>Useful for adjusments of already created offsets.


# Controls Tab
<img width="603" height="683" alt="image" src="https://github.com/user-attachments/assets/6cfc3c37-8c2d-438b-a7f6-cd4c0421c23a" />

## Control Creation

### Creation Setup     
|  | Picture | Explanation |
| - | - | - | 
|**Orientation** | <img width="246" height="30" alt="image" src="https://github.com/user-attachments/assets/6e4ce1a4-ec45-4eba-8fe7-aa063e356559" /> |  Indicates where the control will point in relation to the reference object.
|**Connect** _(Optional)_| <img width="247" height="31" alt="image" src="https://github.com/user-attachments/assets/34ed7128-737d-42dc-b431-0f3079395151" /> | Determines whether the control will be created with a connection to the reference object. <br/> - **Constraint:** Parent and Scale constraint. <br/> - **Direct:** Direct connection in all channels. |
| **Zero Out** _(Optional)_ | <img width="247" height="30" alt="image" src="https://github.com/user-attachments/assets/41a4f7bb-c640-4a0e-af29-d306cc7f47ae" /> | Creates zero out groups, with the control creation.

***
### Control Shapes
![maya_2NtQB0UHsY](https://github.com/user-attachments/assets/b07dfe96-03a7-4f03-be94-0a2d92d217b2)

|  | Explanation |
| - | - |
| <img width="248" height="187" alt="image" src="https://github.com/user-attachments/assets/1c32a509-0e78-4d90-b9ec-4d5bd2be4f6b" /> | -Select every reference object <br/> - Pick one of the shapes to create the control.  <br/>  - Creates controls replicating the selected hierarchy if possible.

***
### Special Shapes
| Name | Picture | Explanation|
| -------- | -------- | -------- |
| Text    | <img width="238" height="48" alt="image" src="https://github.com/user-attachments/assets/31ce8729-60b8-48a6-a371-46d4593ac3ab" /> | Fill the Text Box, then press the icon TXT to create a control with it's text on it.|
| Slider    | <img width="49" height="48" alt="image" src="https://github.com/user-attachments/assets/1ba25c59-33fc-477f-91ff-0f9f9527d2d2" />| Value ranges from 0 to 1.|
| Osipa    | <img width="48" height="48" alt="image" src="https://github.com/user-attachments/assets/dd5e763b-d15c-4950-b243-9b03f9e6843d" /> | Values ranges from -1 to 1.



## Control Edit
### Shape Edit
|  | Selection | <img width="243" height="62" alt="image" src="https://github.com/user-attachments/assets/dc505d20-7962-4cc9-98e9-cc3efdc0be66" /> |
| - | - | - |
| Replace | New Shape + Old Shape | Replace old shape with a new one.
| Combine | New Shape + Old Shape | Combine old shape with new one.
| Swap | New Shape + Old shapes | Replace shapes in batch.
| Copy | Select shapes | Create a clean copy of selected control.
| Mirror | Select shapes | Creates a clean copy of selected control on the other side of X axis.
***
### Shape Resize
|  | <img width="244" height="32" alt="image" src="https://github.com/user-attachments/assets/904838c9-22b1-45c5-bb33-2fdbc04970ea" /> |
| - | - |
| Summary | Change the control size.
***
### Shape Thickness
![maya_gTS9kaFWZc](https://github.com/user-attachments/assets/bb9fcc9b-07f8-4fac-8f58-da2a086bd646)

### Shape Color
<img width="1117" height="465" alt="image" src="https://github.com/user-attachments/assets/e666f19a-beb9-4375-8257-02c6d40f3d0f" />

***
## Reset Attributes
|  | <img width="267" height="33" alt="image" src="https://github.com/user-attachments/assets/e4933a06-c7f8-449f-bae1-36c22ef1c157" /> | 
| - | - |
| Summary | Reset every attribute channel in selection to it's default values.

# Components Tab
<img width="921" height="683" alt="image" src="https://github.com/user-attachments/assets/5989bbfa-ac98-40f8-bb37-033ca96ace82" />

## Helpers
|  | Selection | <img width="617" height="281" alt="image" src="https://github.com/user-attachments/assets/fa54431d-d5fd-4b9d-b73b-ca19252eb223" /> |
| - | - | - |
| Summary | | Helpers are locators into sphere shape that works to visualize volumes and find easiy the center for a pivot without worrying about the hierarchy created by the auto-rig.
|  |  | 
| Create | transform nodes | Create a sphere locator on the position of selection.
| Obj > Temp | Chisel Locator or `template_group` or Nothing | Moves objects to the position of the selected locators created by Chisel.
| Temp > Obj | Chisel Locator or `template_group` or Nothing| Moves locators created by Chisel to the position of the original objects.
| To mid | Master A + Master B + Slave | Creates an offset over Slave and constrain it to the mid point between masters.
| Aim to | Master + Slave | Slave will aim with X axis to Master and it's up vector will be Master's Z axis.

Helpers are designed to interact with the auto-rig's templates for:     
✅  `Axis reference` to visualize center and rotation volume to adjust the joint's positions.     
✅  `Move helper` to skip the auto-rig template hierarchy when it exists.     
✅  `Pivot backup` when the auto-rig breaks and we have to start over.     

This allow to do less iterations around pivot positions and saves the day when things go wrong and the clock it ticking.

https://github.com/user-attachments/assets/dfe5d2a0-a19d-4ec3-a93c-e95289d2dcfa

***
## Quick Setups
### Attribute


|  | Selection | <img width="253" height="67" alt="image" src="https://github.com/user-attachments/assets/17829643-2a40-4801-9406-06b923741ce3" /> | 
|- | - | - |
| Summary |  | Accelerate setups related to attributes.
| << | Attributes from the Channel Box + any objects. | Pick attributes.
| Proxy Attr | Any object from the viewport | Creates an instanced attribute from the picked attributes into the selected objects.
| Set Default | None | Change the default value of the picked attributes to the current value.

https://github.com/user-attachments/assets/bccc193f-feca-4a49-aa08-880984ba66ff

***
### Mesh
|   | <img width="253" height="127" alt="image" src="https://github.com/user-attachments/assets/9bd07ada-47e8-42b0-aad6-afbd79fe7ab5" /> |
| - | - |
| Summary | System created to simplify the selection of meshes for skin copy and build mesh related modules.
|  |  | 
| Source | Mesh, Nurb Surface or Components (Vertex, CVs).
| << | Pick source mesh or components.
| Skin | Copy skin from Source mesh or vertex. Optional: Add influences or bind skin when at copy.
|  Rivet | Creates a Rivet and stick selected transform to closest point to Nurbs Surface or Mesh. Optional: Enable orbital to create a follicle that follows the selected transform.
| SS | Creates a Squash & Stretch system on selection. Optional: Add a name for the module before creation.

https://github.com/user-attachments/assets/1ddb0a3a-b136-4942-bfb0-06926bfe39e8

https://github.com/user-attachments/assets/41cb36d4-e66f-447c-b37a-de99013c518d

***
### Connect
|  | <img width="252" height="32" alt="image" src="https://github.com/user-attachments/assets/debc6287-ca4c-4598-acc6-37cadbd9660a" /> |
| - | - |
| Summary | Creates a direct connection between nodes.
|  |  |
| All | Connects every keyable attribute.
| T | Connects translate attribute.
| R | Connects rotation attribute.
| S | Connects scale attribute.
| V | Connects visibility attribute.
| C | Connects every User Defined attribute (curl, roll, etc).

***
## Ribbon
<img width="291" height="388" alt="image" src="https://github.com/user-attachments/assets/d6dc1881-cc35-4e2e-ad2b-1edefc2194e4" />

### Surface Creation
|  | <img width="258" height="141" alt="image" src="https://github.com/user-attachments/assets/b9c4e2bf-96d6-4889-9570-1fd3d56ef4f4" /> | 
|-|-|
| Summary | Creates a NURBS surface from a selection of transformation nodes. We recommend using a chain of joints as a reference, as it is easier to visualize alongside its orientation axes.
|  |  |
| Up Axis | Inidicates where the normal of the surface will aim.
| Width | Width of the final surface.
| Spans | How many Spans will the surface have.
| Create / Rebuild | If selection is a Nurb Surface, it will rebuild it with the Spans number.
| Create / Rebuild | If selection is a chain of transforms, it will create a surface along it.

### Ribbon System
|  | <img width="257" height="103" alt="image" src="https://github.com/user-attachments/assets/4ee76d83-5340-4870-a3cb-1b8bbd34b8ce" /> |
|- | - |
| Summary | Creates a Ribbon System. By default, the system will create a control and a skin joint by each isoparm.
|  |  |
| Module Name | Optional: Name of the module. If empty, the module will be named after the selected surface.
| # Span Joints | Amount of skinning joints between each control.
| Create | Build module.

**Pro tips:**     
✅ You could select a Joint chain and under _Ribbon_ press `Create`. This will create the nurb surface automatically with the setup in _Surface Creation_.     
✅ The system has a `proxy_skin` object to copy the skin from in case the render mesh result to be too complex.     
✅ The system is created with a `Selection Set`. There you have easy access to the Controls, Deformers and `proxy_skin` for easy access.     

https://github.com/user-attachments/assets/4b281f47-ca33-4941-8428-4a938fa9e5a7


# Surgery Tab
<img width="599" height="680" alt="image" src="https://github.com/user-attachments/assets/fe9c8d2e-f6d9-4f5b-ba1d-13982f8524e0" />


## Deformers
<img width="291" height="397" alt="image" src="https://github.com/user-attachments/assets/c74d88ab-5630-4380-91d9-808f60c04158" />

**Summary:** This section helps to find where things are connected and quickly rename them to trobleshoot and keep them on sight in the node editor.

### Constraint 
| | <img width="246" height="61" alt="image" src="https://github.com/user-attachments/assets/6f5ef2f2-07fb-4897-87ac-652cf1b8ce18" />  |
| - | - |
| Drivers | Select every Node that is driving the current selection via constraint.
| Nodes | Select every Constraint node that drives the current selection.
| Rename | Rename Constraint nodes using selection as reference. Eg: Elbow -> Elbow_parentConstraint.

### Skinning 
| | <img width="246" height="61" alt="image" src="https://github.com/user-attachments/assets/299a9dbf-c97e-4eea-9fd3-0e7f231a271a" /> |
| - | - |
| Joints | Select every joint involved in the skinning of the mesh, nurb surface or lattice.
| Nodes | Select every skin cluster node from selection.
| Rename | Rename skin cluster node using selection as reference. Eg: Body -> Body_skinCluster.

### BlendShape 
| | <img width="246" height="61" alt="image" src="https://github.com/user-attachments/assets/56802a51-fa9e-4fea-a360-ea0b57cf5145" />  | 
| - | - |
| Targets | Select every target from Blendshape from selection if exists.
| Nodes | Select every Blendshape node from selection.
| Rename | Rename Blendshape node using selection as reference. Eg: Face -> Face_blendShape.

### Connections 
| | <img width="245" height="32" alt="image" src="https://github.com/user-attachments/assets/ed44d834-dfb5-46ef-ad2a-a28690f9bcb2" /> |
| - | - |
| Inputs | Select every input from every object in selection.
| Outputs | Select every output from every object in selection.

***
## Others
<img width="290" height="386" alt="image" src="https://github.com/user-attachments/assets/caa2a5fd-9675-4dc1-8f69-c828c79e4da1" />

***
### Axis Visibility
|    | <img width="246" height="32" alt="image" src="https://github.com/user-attachments/assets/5031795d-529b-405d-87b1-cc127ee7f4d8" /> | 
| - | - |
|  |  |
| Show | Display Axis of selection.
| Hide | Hide Axis of selection. If nothing is selected, hide every visible axis.

***
### Joint
|   | <img width="246" height="62" alt="image" src="https://github.com/user-attachments/assets/3e8fffa7-8564-43a8-91e0-eb21bb34a834" /> | 
| - | - |
| Summary | Manage Joint visibility checking Visibility attribute, Radius, Draw Style and OverrideDisplayType.
|  |  |
| Show | Display Joints.
| Hide | Hide Joints.
| + | Increase radius by 0.1.
| - | Decrease radius by 0.1.
| One | Set joint radius to 1.0
| Zero | Set Joint radius to 0.0

***
### Display Type
|  | <img width="245" height="72" alt="image" src="https://github.com/user-attachments/assets/465f5789-fdbd-4168-b8c6-8c4319939137" /> |
| - | - |
| Summary | Manage display type and selection on viewport. Useful to unlock and diagnose unknown rigs.
|  |  |
| Normal | Change to normal display for selection on viewport.
| Template | Chante to template display. Avoid selection on viewport and give the node some kind of transparency.
| Reference | Change to reference display. Avoid selection on viewport and node looks normally.

***
### Lock Nodes
|  | <img width="245" height="33" alt="image" src="https://github.com/user-attachments/assets/e2b082d2-c7e5-4c27-9108-9f7490599f66" /> |
| - | - |
| Lock | Lock nodes, so can't be deleted or modified.
| Unlock | Unlock nodes to be modified.

***
### Clean Nodes
|  | <img width="246" height="32" alt="image" src="https://github.com/user-attachments/assets/b814b1ca-d172-4800-9c56-0b63addce624" /> |
| - | - |
| Unused | Delete Unused nodes.
| Unknown | Delete unknown nodes.


# Filters
|  | <img width="272" height="103" alt="image" src="https://github.com/user-attachments/assets/6fa3065e-09fd-484f-bae3-ab2e3185e159" /> |
| - | - |
| ☑️ Filter |  Only keep selected type. |
| ☑️ Filter out | Take type out of selection. |
| Joint <br/> Locator <br/> Mesh <br/> Nurbs | Filter types.
| Leaf | Filter type for Nodes with no descendants.

