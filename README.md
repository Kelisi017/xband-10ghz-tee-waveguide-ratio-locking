## X-Band Waveguide T-Junction (2:1 @ 10Ghz) with Power Ratio Locking Optimization

This is a personal side project meant to be as a practice. It is inspired by a public HFSS tutorial. All geometry, scripts, and simulation results were recreated from scratch by me. No third party course material or Ansys proprietary files are included. 

### Results
This is a rectangular T junction waveguide (TEE) with a quasi newton method optimized **septum offset** that achieves a **2:1 Power split** at **10Ghz**
Owing to the mirror symmetry nature of the T junction, reversing the septum offset swaps port 2 and 3. We therefore obtain two symmetric optima: 
- at offset = 0.099897, Power 31 = 0.312332, Power 21 = 0.658788. **RL** = 15.39db
- at offset = -0.09318, Power 31 = 0.647061, Power 21 = 0.323684. **RL** = 15.34db

## Method 
### Setting Default Grid Unit
- Modelers -> Units
- Tools -> Options -> General Options -> 3D Modeler -> Drawing -> Edit proper ties of new primitives = True.  
	- ![[Pasted image 20250905174014.png]]
	- The purpose of this click box is to show the properties dialog every time you create a new object/primitive。
- Tools -> Options -> General Options -> HFSS -> Boundary Assignment -> Duplicate Boundaries/mesh operations with geometry = True.  
	- ![[Pasted image 20250905174304.png]]
	- This enable user to copy port and boundary conditions along with the geometry when duplicating the model。 

### Create Models
- ![[Pasted image 20250905174542.png]]
- Click the Box Tool on the top toolbar to create a rectangular solid. Enter the vertex coordinate in the lower right panel, then press enter to confirm。
- ![[Pasted image 20250905175948.png]]
- ![[Pasted image 20250905180044.png]]
- In the same location, dx, dy, dz indicates the width, length, and height of the 3D solid.  
### Add Port
- Right Click -> Selection Mode -> Face
- Right Click -> Assign Excitation -> Wave Port -> Input port name = p1 -> Input number of modes = 1. 
- In the window below, select Integration Line -> Click on the edge of port face and the edge on the opposite side. 
- ![[Pasted image 20250905180531.png]]
- You can view the port on the project manager window, extract "Excitations" drop down bar. ![[Pasted image 20250905180616.png]]
### Add Other Branches
- Right Click -> Selection Mode -> Select Object
- Edit -> Duplicate -> Around Axis (or Ctrl + D) 
- On the window, input the angle of rotation counter clockwise (90 and -90 degrees). 
### Combine/Unite Objects
- Ctrl -> Click to select multiple objects. 
- Modeler -> Boolean -> Unite
### Create Septum
- Create a Rectangular model -> Define it's coordinate by click on the modeler window. 
- Change it's name, "Septum" for example. -> Ok
- On the modeler dropdown trees, Solids -> Vacuum -> Septum -> Create Box. 
- Input it's position and size. In this example we can set a variable in the position coordinate. 

- Select All objects, Boolean and subtract. The blank part is the Minuend, the Tool part is the Subtrahend. 

### 添加求解
- On Project Manager window, Analysis -> Solution Setup -> Advanced. 
	- Input solution frequency -  Enter
- Right Click on 'Setup' -> add frequency sweep. 
	- Sweep Type = Interpolating
	- add Start frequency and Stop Frequency -> Enter. 
### 仿真
- on top toolbar -> HFSS  -> Validation Check. To check for errors. 
- Click on HFSS -> Analyze All

### 查看S参数结果
- Project Manager Window -> Results -> Create Modal Solution Data Report -> Rectangular Plot. 
	- Category: S parameter
	- Quantity: S(p1,p1), S(p2,P1),S(p3,p1)
	- Function : db
### 动画 表面电场分布
- Select Face 
- Project Manager -> Field Overlays-> Plot Fields -> E -> Mag_E
- Extract Field Overlays -> E Field -> Mag_E -> Animate -> Swept: Phase

### 优化设计
- Prompt: at 10GHZ, Power 31 =  2* Power 21

- Power 11 = mag(S(p1,p1))^2
- Power 21 = mag(S(p2,p1))^2
- Power 31 = mag(S(p3,p1))^2
- Right Click Optimetrics option in Project Manager Window -> add -> Parametrics -> Add.
- Options -> Save Field and Mesh 每一次sweep variable, 重新计算一次结果。 
- Calculations -> setup calculations -> Output Variable -> Name: Power 11 ; Expression: mag(S(p1,p1))mag(S(p1,p1)) Repeat the same thing for Power 21 and Power 31. 
### 运行扫描分析
- Open Up Optimetrics dropdown -> right click ParametricSetup1 -> Analyze 
### 添加优化变量
- HFSS -> Design Properties -> Optimization -> Include: True -> Adjust Min Max values.
- Project Managr -> Optimetrics -> add -> Screening & Optimization-> Setup Calculations in the window by typing Calculation: Power31 - 2* Power21 ; Condition = 0 : Goal=0. Acceptable Cost = 0.0005 For example. Choose a Optimizer. 
- Back to The project manager -> Optimetrics -> OptimizationSetup -> Analyze
