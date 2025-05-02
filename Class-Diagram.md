# Redstone Simulator - Object-Oriented Design

```
┌─────────────────────────────┐
│ CircuitSimulator            │  // Main simulation controller
├─────────────────────────────┤
│ - grid: Grid                │  // Reference to the circuit grid
│ - tickRate: number          │  // Simulation speed (ticks per second)
│ - isRunning: boolean        │  // Current simulation state
│ - currentTick: number       │  // Current simulation tick count
├─────────────────────────────┤
│ + start(): void             │  // Begin simulation
│ + stop(): void              │  // Pause simulation
│ + step(): void              │  // Advance one tick
│ + reset(): void             │  // Reset to initial state
│ + setSpeed(rate: number)    │  // Adjust simulation speed
│ + saveCircuit(): string     │  // Serialize circuit to string
│ + loadCircuit(data: string) │  // Load circuit from string
└─────────────────────────────┘
            │
            │ manages
            ▼
┌─────────────────────────────┐
│ Grid                        │  // 2D component container
├─────────────────────────────┤
│ - width: number             │  // Grid width in cells
│ - height: number            │  // Grid height in cells
│ - cells: Cell[][]           │  // 2D array of cells
├─────────────────────────────┤
│ + getCell(x, y): Cell       │  // Get cell at coordinates
│ + placeComponent(...)       │  // Place component at position
│ + removeComponent(x, y)     │  // Remove component at position
│ + resize(w, h): void        │  // Change grid dimensions
│ + clear(): void             │  // Remove all components
└─────────────────────────────┘
            │
            │ contains
            ▼
┌─────────────────────────────┐
│ Cell                        │  // Individual grid position
├─────────────────────────────┤
│ - x: number                 │  // X coordinate
│ - y: number                 │  // Y coordinate
│ - component: Component      │  // Component in this cell (null if empty)
├─────────────────────────────┤
│ + isEmpty(): boolean        │  // Check if cell has no component
│ + getComponent(): Component │  // Get cell's component
│ + setComponent(c: Component)│  // Set cell's component
└─────────────────────────────┘
            │
            │ may contain
            ▼
┌───────────────────────────────────┐
│ «interface»                       │
│ Component                         │  // Base component interface
├───────────────────────────────────┤
│ + powerLevel: number              │  // Current power level (0-15)
│ + orientation: Direction          │  // Component facing direction
│ + connectedSides: Direction[]     │  // Sides that connect to other components
├───────────────────────────────────┤
│ + updateState(neighbors): void    │  // Update component state based on neighbors
│ + getPowerOutput(side): number    │  // Get power level on specific side
│ + canConnect(side): boolean       │  // Check if component can connect on side
│ + onNeighborChange(side): void    │  // React to neighbor state change
└───────────────────────────────────┘
            ▲
            │ implements
            │
┌───────────┼─────────────┼─────────────┼─────────────┐
│           │             │             │             │
▼           ▼             ▼             ▼             ▼
┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│ RedstoneWire  │ │ PowerSource   │ │ RedstoneTorch │ │ Repeater      │
├───────────────┤ ├───────────────┤ ├───────────────┤ ├───────────────┤
│ - connections │ │ - isActive    │ │ - attachment  │ │ - delay       │
│               │ │ - pulseTime   │ │ - burnout     │ │ - locked      │
├───────────────┤ ├───────────────┤ ├───────────────┤ ├───────────────┤
│ + methods...  │ │ + toggle()    │ │ + methods...  │ │ + setDelay()  │
└───────────────┘ │ + methods...  │ └───────────────┘ │ + methods...  │
                  └───────────────┘                   └───────────────┘
                          ▲
                          │ extends
                  ┌───────┴───────┐
                  │               │
                  ▼               ▼
         ┌───────────────┐ ┌───────────────┐
         │ Button        │ │ Switch        │
         ├───────────────┤ ├───────────────┤
         │ - duration    │ │ - persistent  │
         ├───────────────┤ ├───────────────┤
         │ + press()     │ │ + methods...  │
         │ + methods...  │ └───────────────┘
         └───────────────┘
                                  ┌───────────────┐
                                  │ Transistor    │  // New custom component
                                  ├───────────────┤
                                  │ - inputSide   │  // Side for input signal
                                  │ - controlSide │  // Side for control signal
                                  │ - outputSide  │  // Side for output signal
                                  │ - logicMode   │  // AND/OR/XOR mode
                                  ├───────────────┤
                                  │ + setMode()   │  // Change logic mode
                                  │ + methods...  │
                                  └───────────────┘

┌─────────────────────────────┐
│ «enumeration»               │
│ Direction                   │  // Cardinal directions
├─────────────────────────────┤
│ NORTH                       │
│ EAST                        │
│ SOUTH                       │
│ WEST                        │
└─────────────────────────────┘

┌─────────────────────────────┐
│ SignalManager              │  // Handles signal propagation
├─────────────────────────────┤
│ - updateQueue: Component[]  │  // Components to update this tick
│ - nextQueue: Component[]    │  // Components to update next tick
├─────────────────────────────┤
│ + propagateSignals(): void  │  // Process one tick of updates
│ + scheduleUpdate(c): void   │  // Schedule component for update
│ + getUpdateOrder(): void    │  // Get component update sequence
└─────────────────────────────┘

┌─────────────────────────────┐
│ CircuitAnalyzer            │  // Circuit analysis tools
├─────────────────────────────┤
│ - probePoints: Point[]      │  // Signal monitoring locations
│ - history: SignalState[][]  │  // Historical signal data
├─────────────────────────────┤
│ + addProbe(x, y): void      │  // Add monitoring point
│ + getTimingDiagram(): Data  │  // Generate timing diagram
│ + traceSignal(x, y): Path   │  // Trace signal path
└─────────────────────────────┘

┌─────────────────────────────┐
│ UserInterface              │  // UI Controller
├─────────────────────────────┤
│ - selectedComponent: string │  // Currently selected component type
│ - selectedTool: Tool        │  // Currently selected tool
│ - viewPosition: Point       │  // Current view position
│ - zoom: number              │  // Current zoom level
├─────────────────────────────┤
│ + render(): void            │  // Render current state
│ + handleInput(event): void  │  // Process user input
│ + selectTool(tool): void    │  // Change current tool
│ + panView(dx, dy): void     │  // Move view position
└─────────────────────────────┘
```

## Key Design Patterns:

1. **Component Interface**: All redstone elements implement a common interface for uniform handling

2. **Observer Pattern**: Components notify neighbors of state changes to trigger updates

3. **Command Pattern**: User actions are encapsulated as commands for undo/redo functionality

4. **Factory Pattern**: Component creation is handled by factories to encapsulate instantiation logic

5. **Visitor Pattern**: Analysis tools can traverse circuit without modifying component code

6. **Strategy Pattern**: Different signal propagation algorithms can be swapped as needed

7. **Composite Pattern**: Complex components can be built from combinations of basic components

This design provides a flexible foundation for implementing the redstone simulator with clear separation of concerns between simulation logic, component behavior, and user interface.