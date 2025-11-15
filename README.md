# Weighing Machine System - Design Documentation

## Requirements

### Functional Requirements
1. **Weight Measurement**: Measure weight using existing Imperial weighing machine (pounds)
2. **Unit Conversion**: Convert weight from pounds to kilograms
3. **Client Compatibility**: Provide metric (kg) interface to clients expecting metric units
4. **Existing System Integration**: Use existing Imperial weighing machine without modification

### Non-Functional Requirements
1. **Compatibility**: Work with existing third-party weighing machines
2. **No Modification**: Cannot change existing Imperial weighing machine code
3. **Flexibility**: Easy to add support for other unit conversions
4. **Maintainability**: Clear separation between adapter and adaptee

## Objectives

### Primary Objectives
1. **Implement Adapter Pattern**: Bridge incompatible interfaces
2. **Unit Conversion**: Convert Imperial (pounds) to Metric (kilograms)
3. **Interface Compatibility**: Make existing Imperial machine work with metric-expecting clients
4. **Encapsulation**: Hide conversion logic from client

### Design Objectives
1. Create a flexible adapter for unit conversion
2. Follow SOLID principles (especially Open/Closed and Single Responsibility)
3. Use appropriate design pattern for interface incompatibility
4. Make integration seamless for clients

## Design Pattern Used

### Adapter Pattern (Implemented)
**Purpose**: Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

**Problem Statement**:
- **Client**: Expects weight in kilograms (metric)
- **Existing System**: Returns weight in pounds (imperial)
- **Challenge**: Cannot modify the existing Imperial weighing machine
- **Solution**: Create an adapter to convert pounds to kilograms

**Implementation**:
- **Target Interface**: `WeighingMachineAdapter` (what client expects - kg)
- **Adaptee Interface**: `ImperialWeighingMachine` (existing system - pounds)
- **Adaptee Implementation**: `ImperialWeighingMachineImpl` (concrete Imperial machine)
- **Adapter**: `WeightMachineAdapterImpl` (converts pounds to kg)

**How it works**:
```java
// Existing system (Adaptee) - returns pounds
ImperialWeighingMachine imperialMachine = new ImperialWeighingMachineImpl(25.0);
double pounds = imperialMachine.getWeightInPounds(); // 25 pounds

// Adapter - converts to kilograms
WeighingMachineAdapter adapter = new WeightMachineAdapterImpl(imperialMachine);
double kg = adapter.getWeightInKg(); // 11.25 kg (25 * 0.45)

// Client uses adapter, gets weight in kg
System.out.println("Weight in KG: " + kg);
```

**Benefits**:
- **Reusability**: Uses existing Imperial machine without modification
- **Decoupling**: Client doesn't know about Imperial machine
- **Single Responsibility**: Adapter handles only conversion logic
- **Flexibility**: Easy to add adapters for other units (grams, ounces)
- **Open/Closed Principle**: Existing code remains unchanged

**Real-World Analogy**:
- **Power Adapter**: US plug (110V) → European socket (220V)
- **Language Translator**: English speaker ↔ Translator ↔ Spanish speaker
- **Card Reader**: USB-C laptop ↔ Card Reader ↔ SD Card

## UML Class Diagram

```mermaid
classDiagram
    %% ========================================
    %% CLIENT
    %% ========================================
    class MetricWeighingMachine {
        <<client>>
        +main(String[])$ void
    }

    %% ========================================
    %% TARGET INTERFACE (What Client Expects)
    %% ========================================
    class WeighingMachineAdapter {
        <<interface>>
        +getWeightInKg() double
    }

    %% ========================================
    %% ADAPTER (Converts Pounds to KG)
    %% ========================================
    class WeightMachineAdapterImpl {
        -ImperialWeighingMachine imperialWeighingMachine
        +WeightMachineAdapterImpl(ImperialWeighingMachine)
        +getWeightInKg() double
    }

    %% ========================================
    %% ADAPTEE INTERFACE (Existing System)
    %% ========================================
    class ImperialWeighingMachine {
        <<interface>>
        +getWeightInPounds() double
    }

    %% ========================================
    %% ADAPTEE IMPLEMENTATION (Third-party System)
    %% ========================================
    class ImperialWeighingMachineImpl {
        -double weightInPounds
        +ImperialWeighingMachineImpl(double)
        +getWeightInPounds() double
    }

    %% ========================================
    %% ADAPTER PATTERN RELATIONSHIPS
    %% ========================================
    WeighingMachineAdapter <|.. WeightMachineAdapterImpl : implements
    ImperialWeighingMachine <|.. ImperialWeighingMachineImpl : implements
    WeightMachineAdapterImpl --> ImperialWeighingMachine : adapts
    WeightMachineAdapterImpl ..> ImperialWeighingMachineImpl : uses

    %% ========================================
    %% CLIENT RELATIONSHIPS
    %% ========================================
    MetricWeighingMachine ..> WeighingMachineAdapter : uses
    MetricWeighingMachine ..> WeightMachineAdapterImpl : creates
    MetricWeighingMachine ..> ImperialWeighingMachineImpl : creates
```

## Adapter Pattern Structure Diagram

```mermaid
classDiagram
    class Client {
        <<client>>
    }
    
    class Target {
        <<interface>>
        +request() void
    }
    
    class Adapter {
        -Adaptee adaptee
        +request() void
    }
    
    class Adaptee {
        +specificRequest() void
    }
    
    Client ..> Target : uses
    Target <|.. Adapter : implements
    Adapter --> Adaptee : adapts
    
    note for Target "Interface expected by client"
    note for Adaptee "Existing incompatible interface"
    note for Adapter "Converts Target calls to Adaptee calls"
```

## Component Interaction Diagram

```mermaid
flowchart LR
    Client[Client<br/>MetricWeighingMachine<br/>Expects: KG]
    
    Target[Target Interface<br/>WeighingMachineAdapter<br/>getWeightInKg]
    
    Adapter[Adapter<br/>WeightMachineAdapterImpl<br/>Conversion Logic]
    
    Adaptee[Adaptee<br/>ImperialWeighingMachine<br/>getWeightInPounds]
    
    Client -->|Uses| Target
    Target -.->|Implemented by| Adapter
    Adapter -->|Wraps| Adaptee
    Adaptee -->|Returns| Pounds[25 pounds]
    Adapter -->|Converts| KG[11.25 kg]
    KG -->|Returns to| Client
    
    style Client fill:#e3f2fd
    style Target fill:#fff3e0
    style Adapter fill:#c8e6c9
    style Adaptee fill:#ffccbc
    style Pounds fill:#ffebee
    style KG fill:#e8f5e9
```

## Sequence Diagram - Weight Conversion Flow

```mermaid
sequenceDiagram
    participant Client as MetricWeighingMachine
    participant Adapter as WeightMachineAdapterImpl
    participant Adaptee as ImperialWeighingMachineImpl

    Note over Client: Client wants weight in KG
    
    Client->>Adaptee: new ImperialWeighingMachineImpl(25.0)
    activate Adaptee
    Adaptee->>Adaptee: weightInPounds = 25.0
    deactivate Adaptee
    
    Client->>Adapter: new WeightMachineAdapterImpl(imperialMachine)
    activate Adapter
    Adapter->>Adapter: imperialWeighingMachine = imperialMachine
    deactivate Adapter
    
    Client->>Adapter: getWeightInKg()
    activate Adapter
    
    Adapter->>Adaptee: getWeightInPounds()
    activate Adaptee
    Adaptee-->>Adapter: 25.0 pounds
    deactivate Adaptee
    
    Adapter->>Adapter: Convert: 25.0 * 0.45 = 11.25
    Note over Adapter: Conversion Formula:<br/>1 pound = 0.45 kg (approx)
    
    Adapter-->>Client: 11.25 kg
    deactivate Adapter
    
    Note over Client: Client receives weight in KG
```

## Detailed Sequence Diagram with Object Lifelines

```mermaid
sequenceDiagram
    participant Main as main()
    participant Client as MetricWeighingMachine
    participant AdapterIntf as WeighingMachineAdapter
    participant Adapter as WeightMachineAdapterImpl
    participant AdapteeIntf as ImperialWeighingMachine
    participant Adaptee as ImperialWeighingMachineImpl

    Note over Main: Step 1: Create Adaptee
    Main->>Adaptee: new(25.0)
    activate Adaptee
    Adaptee->>Adaptee: this.weightInPounds = 25.0
    Adaptee-->>Main: imperialWeighingMachine
    deactivate Adaptee

    Note over Main: Step 2: Create Adapter
    Main->>Adapter: new(imperialWeighingMachine)
    activate Adapter
    Adapter->>Adapter: this.imperialWeighingMachine = imperialWeighingMachine
    Adapter-->>Main: weightMachineAdapter
    deactivate Adapter

    Note over Main: Step 3: Request Weight in KG
    Main->>AdapterIntf: getWeightInKg()
    AdapterIntf->>Adapter: getWeightInKg()
    activate Adapter
    
    Adapter->>AdapteeIntf: getWeightInPounds()
    AdapteeIntf->>Adaptee: getWeightInPounds()
    activate Adaptee
    Adaptee-->>AdapteeIntf: 25.0
    deactivate Adaptee
    AdapteeIntf-->>Adapter: 25.0
    
    Adapter->>Adapter: weightInKg = 25.0 * 0.45
    Note over Adapter: weightInKg = 11.25
    
    Adapter-->>AdapterIntf: 11.25
    deactivate Adapter
    AdapterIntf-->>Main: 11.25
    
    Main->>Main: print("Weight in KG: 11.25")
```

## Class Responsibilities

### MetricWeighingMachine (Client)
- **Purpose**: Client that expects weight in metric units (kilograms)
- **Responsibilities**:
  - Create Imperial weighing machine instance
  - Create adapter instance
  - Request weight in kilograms
  - Display result
- **Pattern Role**: Client in Adapter Pattern
- **Key Point**: Unaware of Imperial machine; only knows adapter interface

### WeighingMachineAdapter (Target Interface)
- **Purpose**: Interface expected by client (metric units)
- **Responsibilities**:
  - Define `getWeightInKg()` method
  - Provide contract for metric weight retrieval
- **Pattern Role**: Target Interface in Adapter Pattern
- **Return Type**: `double` (weight in kilograms)

### WeightMachineAdapterImpl (Adapter)
- **Purpose**: Converts Imperial (pounds) to Metric (kilograms)
- **Responsibilities**:
  - Hold reference to Imperial weighing machine
  - Call `getWeightInPounds()` on adaptee
  - Convert pounds to kilograms using formula
  - Return converted weight
- **Pattern Role**: Adapter in Adapter Pattern
- **Conversion Formula**: `kg = pounds * 0.45` (approximately)
- **Key Methods**:
  - Constructor: Accepts `ImperialWeighingMachine`
  - `getWeightInKg()`: Performs conversion

### ImperialWeighingMachine (Adaptee Interface)
- **Purpose**: Interface of existing system (imperial units)
- **Responsibilities**:
  - Define `getWeightInPounds()` method
  - Provide contract for imperial weight retrieval
- **Pattern Role**: Adaptee Interface in Adapter Pattern
- **Return Type**: `double` (weight in pounds)

### ImperialWeighingMachineImpl (Adaptee Implementation)
- **Purpose**: Existing third-party weighing machine (US model)
- **Responsibilities**:
  - Store weight reading in pounds
  - Return weight in pounds
- **Pattern Role**: Adaptee in Adapter Pattern
- **Key Point**: Cannot be modified (third-party/legacy code)

## Conversion Logic

### Pounds to Kilograms Conversion
```java
// Formula used in adapter
double weightInKg = weightInPound * 0.45;

// Standard conversion (more accurate)
// 1 pound = 0.453592 kg
```

**Example Calculations**:
| Pounds | Calculation | Kilograms (Approx) | Kilograms (Exact) |
|--------|-------------|-------------------|-------------------|
| 25.0   | 25 * 0.45   | 11.25            | 11.34            |
| 50.0   | 50 * 0.45   | 22.50            | 22.68            |
| 100.0  | 100 * 0.45  | 45.00            | 45.36            |
| 150.0  | 150 * 0.45  | 67.50            | 68.04            |

**Note**: The implementation uses `0.45` for simplicity. For precise applications, use `0.453592`.

## Relationship Types

| From | To | Relationship | Type | Description |
|------|-----|--------------|------|-------------|
| WeighingMachineAdapter | WeightMachineAdapterImpl | Implementation | implements | Adapter implements target interface |
| ImperialWeighingMachine | ImperialWeighingMachineImpl | Implementation | implements | Adaptee implements adaptee interface |
| WeightMachineAdapterImpl | ImperialWeighingMachine | Composition | adapts | Adapter wraps adaptee |
| WeightMachineAdapterImpl | ImperialWeighingMachineImpl | Dependency | uses | Adapter uses concrete adaptee |
| MetricWeighingMachine | WeighingMachineAdapter | Dependency | uses | Client uses target interface |
| MetricWeighingMachine | WeightMachineAdapterImpl | Dependency | creates | Client creates adapter |
| MetricWeighingMachine | ImperialWeighingMachineImpl | Dependency | creates | Client creates adaptee |

## Key Design Insights

### Strengths
1. **No Modification**: Existing Imperial machine code remains unchanged
2. **Reusability**: Can reuse existing Imperial weighing machine
3. **Flexibility**: Easy to add new adapters (e.g., for grams, ounces, stones)
4. **Decoupling**: Client doesn't know about Imperial machine
5. **Single Responsibility**: Adapter only handles conversion
6. **Interface Segregation**: Clear separation of concerns

### Current Implementation
1. **Simple Conversion**: Uses basic multiplication for pounds to kg
2. **One-Way Adapter**: Only converts pounds → kg (not bidirectional)
3. **Single Adaptee**: Works with one Imperial machine at a time
4. **Approximation**: Uses 0.45 instead of exact 0.453592

### Limitations
1. **Approximate Conversion**: Not using exact conversion factor
2. **No Validation**: Doesn't validate negative weights or extreme values
3. **No Error Handling**: No exception handling for null references
4. **Single Unit**: Only supports pounds → kg conversion
5. **Tight Coupling**: Adapter tightly coupled to `ImperialWeighingMachine`

### Potential Enhancements

#### 1. Precise Conversion
```java
public class WeightMachineAdapterImpl implements WeighingMachineAdapter {
    private static final double POUNDS_TO_KG = 0.453592;
    
    @Override
    public double getWeightInKg() {
        double weightInPound = imperialWeighingMachine.getWeightInPounds();
        return weightInPound * POUNDS_TO_KG;
    }
}
```

#### 2. Two-Way Adapter (Bidirectional)
```java
public interface WeightConverter {
    double convertToKg(double pounds);
    double convertToPounds(double kg);
}

public class TwoWayWeightAdapter implements WeightConverter {
    private static final double POUNDS_TO_KG = 0.453592;
    
    @Override
    public double convertToKg(double pounds) {
        return pounds * POUNDS_TO_KG;
    }
    
    @Override
    public double convertToPounds(double kg) {
        return kg / POUNDS_TO_KG;
    }
}
```

#### 3. Strategy Pattern for Multiple Units
```java
interface UnitConversionStrategy {
    double convert(double value);
}

class PoundsToKgStrategy implements UnitConversionStrategy {
    public double convert(double pounds) {
        return pounds * 0.453592;
    }
}

class PoundsToGramsStrategy implements UnitConversionStrategy {
    public double convert(double pounds) {
        return pounds * 453.592;
    }
}

class UniversalWeightAdapter implements WeighingMachineAdapter {
    private ImperialWeighingMachine machine;
    private UnitConversionStrategy strategy;
    
    public UniversalWeightAdapter(ImperialWeighingMachine machine, 
                                  UnitConversionStrategy strategy) {
        this.machine = machine;
        this.strategy = strategy;
    }
    
    @Override
    public double getWeightInKg() {
        return strategy.convert(machine.getWeightInPounds());
    }
}
```

#### 4. Factory Pattern for Adapters
```java
interface WeightAdapterFactory {
    WeighingMachineAdapter createAdapter(ImperialWeighingMachine machine);
}

class PoundsToKgAdapterFactory implements WeightAdapterFactory {
    public WeighingMachineAdapter createAdapter(ImperialWeighingMachine machine) {
        return new WeightMachineAdapterImpl(machine);
    }
}

class PoundsToGramsAdapterFactory implements WeightAdapterFactory {
    public WeighingMachineAdapter createAdapter(ImperialWeighingMachine machine) {
        return new PoundsToGramsAdapter(machine);
    }
}
```

#### 5. Add Validation and Error Handling
```java
public class WeightMachineAdapterImpl implements WeighingMachineAdapter {
    private ImperialWeighingMachine imperialWeighingMachine;
    private static final double POUNDS_TO_KG = 0.453592;
    private static final double MAX_WEIGHT = 1000.0; // Max 1000 pounds
    
    public WeightMachineAdapterImpl(ImperialWeighingMachine machine) {
        if (machine == null) {
            throw new IllegalArgumentException("Weighing machine cannot be null");
        }
        this.imperialWeighingMachine = machine;
    }
    
    @Override
    public double getWeightInKg() {
        double weightInPound = imperialWeighingMachine.getWeightInPounds();
        
        if (weightInPound < 0) {
            throw new IllegalStateException("Weight cannot be negative: " + weightInPound);
        }
        
        if (weightInPound > MAX_WEIGHT) {
            throw new IllegalStateException("Weight exceeds maximum: " + weightInPound);
        }
        
        return weightInPound * POUNDS_TO_KG;
    }
}
```

#### 6. Support Multiple Weight Units
```java
public enum WeightUnit {
    POUNDS, KILOGRAMS, GRAMS, OUNCES, STONES
}

public interface UniversalWeighingMachine {
    double getWeight(WeightUnit unit);
}

public class UniversalWeightAdapter implements UniversalWeighingMachine {
    private ImperialWeighingMachine imperialMachine;
    
    @Override
    public double getWeight(WeightUnit unit) {
        double pounds = imperialMachine.getWeightInPounds();
        
        switch (unit) {
            case POUNDS: return pounds;
            case KILOGRAMS: return pounds * 0.453592;
            case GRAMS: return pounds * 453.592;
            case OUNCES: return pounds * 16;
            case STONES: return pounds * 0.0714286;
            default: throw new IllegalArgumentException("Unknown unit: " + unit);
        }
    }
}
```

## Testing Scenarios

### Basic Conversion Test
**Input**:
```java
ImperialWeighingMachine machine = new ImperialWeighingMachineImpl(25.0);
WeighingMachineAdapter adapter = new WeightMachineAdapterImpl(machine);
double kg = adapter.getWeightInKg();
```

**Expected Output**:
```
Weight in KG: 11.25
```

**Calculation**: `25.0 * 0.45 = 11.25`

### Multiple Weight Tests

| Test Case | Pounds | Expected KG (0.45) | Expected KG (0.453592) |
|-----------|--------|-------------------|------------------------|
| Baby      | 10.0   | 4.5              | 4.54                   |
| Child     | 50.0   | 22.5             | 22.68                  |
| Adult     | 150.0  | 67.5             | 68.04                  |
| Heavy     | 200.0  | 90.0             | 90.72                  |

### Edge Cases
```java
// Zero weight
ImperialWeighingMachine zeroMachine = new ImperialWeighingMachineImpl(0.0);
WeighingMachineAdapter adapter = new WeightMachineAdapterImpl(zeroMachine);
// Expected: 0.0 kg

// Large weight
ImperialWeighingMachine heavyMachine = new ImperialWeighingMachineImpl(500.0);
WeighingMachineAdapter adapter = new WeightMachineAdapterImpl(heavyMachine);
// Expected: 225.0 kg

// Fractional weight
ImperialWeighingMachineImpl preciseM = new ImperialWeighingMachineImpl(12.5);
WeighingMachineAdapter adapter = new WeightMachineAdapterImpl(preciseM);
// Expected: 5.625 kg
```

## Real-World Applications

### 1. Weight Conversion Systems
- Gym equipment (US equipment in European gyms)
- Medical devices (patient weighing in different countries)
- Luggage scales (airport weight limits in different units)
- Kitchen scales (recipe conversions)

### 2. Interface Compatibility
- Legacy system integration
- Third-party API integration
- Database adapters (SQL → NoSQL)
- Protocol converters (HTTP → WebSocket)

### 3. Unit Conversion
- Temperature (Fahrenheit ↔ Celsius)
- Distance (Miles ↔ Kilometers)
- Currency (USD ↔ EUR)
- Time zones (EST ↔ GMT)

### 4. Hardware Adapters
- Power adapters (voltage conversion)
- USB adapters (USB-A → USB-C)
- HDMI adapters (HDMI → VGA)
- Card readers (SD → USB)

## Adapter Pattern vs Other Patterns

### Adapter vs Decorator
| Aspect | Adapter | Decorator |
|--------|---------|-----------|
| Purpose | Change interface | Add functionality |
| Structure | Wraps incompatible object | Wraps compatible object |
| Interface | Different interface | Same interface |
| Goal | Make it work | Make it better |

### Adapter vs Facade
| Aspect | Adapter | Facade |
|--------|---------|--------|
| Purpose | Convert one interface to another | Simplify complex subsystem |
| Complexity | Works with single class | Works with multiple classes |
| Direction | One-to-one | Many-to-one |
| Goal | Compatibility | Simplification |

### Adapter vs Bridge
| Aspect | Adapter | Bridge |
|--------|---------|--------|
| Purpose | Make existing classes work | Separate abstraction from implementation |
| Timing | After classes are designed | During design phase |
| Focus | Compatibility | Flexibility |
| Structure | Wrapper | Separate hierarchies |

## Advantages of Adapter Pattern

1. **Reusability**: Reuse existing incompatible classes
2. **Single Responsibility**: Adapter handles only conversion
3. **Open/Closed Principle**: Add adapters without modifying existing code
4. **Decoupling**: Client and adaptee don't know about each other
5. **Flexibility**: Can adapt multiple adaptees with different adapters

## Disadvantages of Adapter Pattern

1. **Additional Complexity**: Introduces extra layer
2. **Overhead**: Small performance overhead due to indirection
3. **Multiple Adapters**: May need many adapters for different combinations
4. **Understanding**: Need to understand both interfaces

## Conclusion

This weighing machine system effectively demonstrates the **Adapter Pattern**, providing:
- Seamless integration of incompatible interfaces (Imperial → Metric)
- Reuse of existing third-party weighing machine without modification
- Clear separation of conversion logic
- Flexible and maintainable design
- Foundation for supporting multiple unit conversions

The pattern is extensible and can be enhanced with precise conversion factors, validation, error handling, and support for additional weight units through Strategy and Factory patterns.
