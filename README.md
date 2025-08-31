# Refactoring Report - Phase 2

## 1. Apply Facade Pattern
- Created `CompilerFacade` class to simplify access to various compilation stages.  
- All calls to `CodeGenerator`, `Parser`, and `LexicalAnalyzer` classes are now done through this facade.

## 2. Apply Polymorphism / Strategy in Parser
- Replaced switch-case for `Action` using an `ActionHandler` interface and classes: `ShiftActionHandler`, `ReduceActionHandler`, `AcceptActionHandler`.  
- This allows shift/reduce/accept operations to be handled polymorphically.

## 3. Separate Query From Modifier
- In `CodeGenerator`, the `resolvePid` method was separated from the `pid` method so that Query and Modifier are distinct.  
- This made the logic for checking and creating variable addresses and registering them in the stack independent.

## 4. Extract Method and Rename Variable
- In several long methods, sections of code were extracted into smaller methods (e.g., `fromString` in `Action.java`).  
- Some variables were renamed with more descriptive names to improve readability.

## 5. Replace magic numbers/strings with constants in Action
- Constants such as `"acc"`, `'r'`, `'s'` in `Action.java` were replaced with constant variables.  
- Purpose: reduce errors, improve readability and maintainability.

## 6. Add resolvePid method in CodeGenerator and Action.fromString; minimal safe refactor
- Added `resolvePid` method to separate the logic of finding variable addresses in `CodeGenerator`.  
- Also added `Action.fromString` as a helper method to convert a string to an `Action`.

---

# Questions

### 1. Three Categories of GoF Design Patterns
- **Creational Patterns:** Simplify or make object creation flexible. Example: Factory Method, Singleton.  
- **Structural Patterns:** Connect classes or objects to make overall structure flexible. Example: Facade, Decorator.  
- **Behavioral Patterns:** Manage algorithms and behaviors between objects. Example: Strategy, Observer.

### 2. Category of Patterns Used in Phase 1
###CODE

### 3. Suitable Design Pattern for Smart Energy Management System
###CODE

### 4. SOLID Principles in Factory Pattern
- **S (Single Responsibility):** Factory is responsible for creating objects and separated from extra logic → achieved.  
- **O (Open/Closed):** Factory can be extended to produce new types without modifying existing classes → achieved.  
- **L (Liskov Substitution):** Product subclasses can replace the base product → achieved.  
- **I (Interface Segregation):** Factory usually uses a simple interface; clients don’t depend on extra methods → achieved.  
- **D (Dependency Inversion):** Factory depends on abstractions, not concrete implementations → achieved.

### 5. Short Concepts
- **Clean Code:** Code that is readable, maintainable, and extensible.  
- **Technical Debt:** Short-term design or implementation decisions that will require fixing later.  
- **Code Smell:** Indicators of problematic code or weak design requiring refactoring.

### 6. Five Categories of Code Smells (refactoring.guru)
- **Bloaters:** Large classes or methods that increase complexity.  
- **Object-Orientation Abusers:** Weak OOP patterns, e.g., excessive `static` usage or bad inheritance.  
- **Change Preventers:** Designs that make changes hard or costly.  
- **Dispensables:** Extra, duplicate, or unused code.  
- **Couplers:** Classes/modules that are overly dependent on each other.

### 7. Feature Envy
- **Category:** Object-Orientation Abusers  
- **Suggested Refactor:** Move Method, Extract Method, Inline Method  
- **When to Ignore:** When direct access to another class’s data is simpler or more logical than moving a method and refactoring introduces unnecessary complexity.

### 8. Example Code Smells in the Project
1. **Long Method**  
   - **Where:** `Main.java` – `loopOnGUI()` (~50+ lines)  
   - **Why:** Multiple responsibilities: logging, status checking, file writing, code generation, XML output  
   - **Fix:** Extract methods: `logDiagramStatus()`, `handleCodeGeneration()`, `writeDiagramXmlIfOk()`

2. **Large Class**  
   - **Where:** `Main.java` (~200+ lines)  
   - **Why:** Mixed responsibilities — violates SRP  
   - **Fix:** Extract CLI handler, GUI runner, XML code into separate classes: `CommandLineProcessor`, `GuiLoopController`

3. **Duplicated Code**  
   - **Where:** Printing diagram status in `generateInfoForXML()` and `loopOnGUI()`  
   - **Why:** Nearly identical output  
   - **Fix:** Create helper method `printDiagramStatus(DiagramLike diagram)`

4. **Primitive Obsession**  
   - **Where:** Passing raw `String` paths in `Main.main`  
   - **Why:** Magic strings; no type safety  
   - **Fix:** Create `ConfigPaths` object with typed fields

5. **Magic Numbers**  
   - **Where:** `loopOnGUI()` uses `counter % 15` and `counter % 4`  
   - **Why:** No symbolic meaning  
   - **Fix:** Use constants like `STATUS_LOG_INTERVAL` and `GENERATION_INTERVAL`

6. **Shotgun Surgery**  
   - **Where:** `setDataByNode()` in `ClassStructure` and `ClassDiagram`  
   - **Why:** XML changes require edits in multiple places  
   - **Fix:** Extract XML parsing into utility class `XmlNodeMapper`

7. **Feature Envy**  
   - **Where:** `ClassDiagram.getAllProblems()` manipulates `TClass` internals  
   - **Why:** Responsibility mismatch  
   - **Fix:** Push checks for attribute/method/class name conflicts into `TClass`

8. **Temporary Field**  
   - **Where:** Main static fields `documentFactory`, `documentBuilder`, `transformer`  
   - **Why:** Only needed during GUI initialization  
   - **Fix:** Encapsulate into `GuiContext` used only in GUI mode

9. **Multithreaded Risk Without Synchronization**  
   - **Where:** `CommandExecutor.logOutput()`  
   - **Why:** Threads logging to `System.out` risk interleaving  
   - **Fix:** Keep `log()` synchronized and ensure ordered output via thread joining

10. **Data Clumps**  
    - **Where:** `diagramInfoDirectory`, `phase1Directory`, other C files, headers always passed together  
    - **Why:** Indicates grouping needed  
    - **Fix:** Wrap into `Phase2Paths` DTO

### 9. Formatter Plugin
- **Function:** Formats source code according to predefined rules (indentation, spacing, line wrapping)  
- **Benefit:** Improves code readability and reduces code smells from messy structure  
- **Relation to Refactoring:** Makes refactors safer and easier to review by producing uniform, readable code

