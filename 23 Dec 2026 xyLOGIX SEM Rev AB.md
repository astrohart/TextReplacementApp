# The xyLOGIX Software Engineering Manifesto

Revision: AB  
Last Updated: 23 December 2026  
Previous Revision: AA (26 September 2026)

By Brian C. Hart, Ph.D.  
Copyright © 2026 by xyLOGIX, LLC. All rights reserved.

This document outlines the software-development hills we'll die on, here at xyLOGIX.

## Revision AB Scope

> **One algorithm, one authoritative implementation.** At the second use, call the existing owner. If the first caller contains the only implementation, extract it and route both callers through it.

Revision AB extends Revision AA. It applies the **Lesser Single Responsibility Principle** to the decisions inside a method, across classes and across projects. A caller decides *when* it needs a result. The owner knows *how* to produce it. In `LINQPad.CommandLine`, the parser and its orchestrator can each request a default without independently maintaining the rules for creating one.

AB makes that principle concrete in strategy selection, shared state, ordered workflows, cleanup, diagnostics and review. It preserves AA's public interface implementations and harmless no-op setters, Z's fluent construction rules and the Windows Forms conventions refined through Y.

The sections below contain the current rules. The [revision history](#revision-history) records how they evolved. Use this edition as the starting point for the next revision.

### Finding a rule

| Question | Go to |
| --- | --- |
| Would one correction have to be made twice? | [Algorithm ownership](#the-lesser-single-responsibility-principle) · [The parser fallback](#the-parser-fallback) |
| What varies, and who owns the state? | [Choosing an owner](#choosing-an-owner) · [Selecting a strategy](#selecting-a-strategy) |
| Which algorithm runs next, and when are we done? | [Choosing a workflow](#choosing-a-workflow) · [A batch import](#a-batch-import) · [Construction order](#canonical-workflow-family-construction-order) |
| What must a C# method guarantee? | [Implementation manual](#the-xylogix-c-implementation-manual) · [Validation](#validate-at-every-method-boundary) · [Empty collections](#empty-collection-results) · [Cleanup](#cleanup-in-finally) · [Diagnostics](#diagnostics-belong-to-the-writer) |
| How do we expose and construct objects? | [Public interface members](#implement-interface-members-as-ordinary-public-members) · [Harmless assignments](#harmless-no-op-policy-boundaries) · [Fluent construction](#fluent-programming) |
| Which state may workers share? | [Workflow context](#context-design) · [Concurrency](#deterministic-execution-under-concurrency) · [Iterator lifetime](#iterators-and-the-lifetime-of-work) |
| What belongs to a Windows Form? | [Form files](#mandatory-form-source-family-triplet) · [Dialog lifecycle](#dialog-contracts-and-lifecycle) · [UI thread](#windows-forms-thread-ownership) |
| How do we verify and hand off a change? | [Tests](#regression-tests-for-shared-algorithms) · [Audits](#auditing-algorithm-ownership) · [Documentation](#documenting-the-design) · [Pre-commit checklist](#pre-commit-engineering-checklist) |

## Why xyLOGIX Must Have SOLID Software

SOLID gives us five questions to ask about a design. Who owns the decision? What should be easy to extend? What can a caller rely on? Which operations does the caller need? Which way do the dependencies point?

The C# excerpts illustrate individual decisions. Alternatives are independent examples, even when they reuse a type name. Imports, unrelated members, routine diagnostics, attributes and XML documentation may be omitted for clarity. Keep each hand-written top-level type in its own file. Examples marked **Bad** deliberately show a defect. The [implementation manual](#the-xylogix-c-implementation-manual) supplies the production conventions.

### **S - Single Responsibility Principle (SRP)**

Give a class, property or method one cohesive job and one reason to change. In C# we also keep each type declaration in its own file. At the [algorithm level](#the-lesser-single-responsibility-principle), check that every caller relies on the same source for the same rule.

A class can have too many jobs. A single job can also have too many owners. We check for both.

**Bad:** A class that holds user data AND prints it.

```csharp
public class User
{
    public string Name { get; set; }

    // This is bad! The User class shouldn't worry about printing.
    public void PrintUserReport()
    {
        Console.WriteLine("User Report: " + Name);
    }
}

```

**Good:** Split the jobs into two classes.

```csharp
public class User
{
    public string Name { get; set; }
}

public class UserPrinter
{
    public void PrintReport(User user)
    {
        if (user == null) return;
        if (string.IsNullOrWhiteSpace(user.Name)) return;

        Console.WriteLine("User Report: " + user.Name);
    }
}
```

`User` is a plain old CLR object (POCO). When we use it to carry data across a boundary, it also serves as a data transfer object (DTO). `UserPrinter` owns the presentation of that data.

---

### **O - Open/Closed Principle (OCP)**

Keep stable callers closed to changes along a known axis of variation. New behavior can enter through a contract those callers already use. A factory, mapping or configuration may still need to change.

**Bad:** If we add a new shape, we have to change the calculator class.

```csharp
public class AreaCalculator
{
    public double CalculateArea(object shape)
    {
        if (shape is Rectangle)
            return ((Rectangle)shape).Width * ((Rectangle)shape).Height;

        // If we add a Circle, we have to change this class!
        return 0;
    }
}
```

**Good.** Let each shape own its area calculation. In this example zero is a valid area. A `Try` operation distinguishes zero from a missing or invalid measurement. The dimensions remain stable for the duration of a call.

```csharp
public interface IShape
{
    bool TryGetArea(out double area);
}

internal static class Measure
{
    internal static bool IsValid(double value)
    {
        var result = false;

        if (double.IsNaN(value)) return result;
        if (double.IsInfinity(value)) return result;

        result = value >= 0;
        return result;
    }
}

public class Rectangle : IShape
{
    public double Width { [DebuggerStepThrough] get; [DebuggerStepThrough] set; }
    public double Height { [DebuggerStepThrough] get; [DebuggerStepThrough] set; }

    public bool TryGetArea(out double area)
    {
        var result = false;
        area = 0d;

        if (!Measure.IsValid(Width)) return result;
        if (!Measure.IsValid(Height)) return result;

        var product = Width * Height;
        if (!Measure.IsValid(product)) return result;

        area = product;
        result = true;
        return result;
    }
}

public class AreaCalculator
{
    public bool TryCalculateArea(IShape shape, out double area)
    {
        var result = false;
        area = 0d;

        if (shape == null) return result;
        if (!shape.TryGetArea(out var measuredArea)) return result;
        if (!Measure.IsValid(measuredArea)) return result;

        area = measuredArea;
        result = true;
        return result;
    }
}
```

---

### **L - Liskov Substitution Principle (LSP)**

Code written against a base type must keep working when given any legitimate subtype. A subtype must accept the inputs the base contract permits and preserve its promised results, invariants and failure behavior. The reverse substitution is not required.

**Bad.** A contract promising that every bird can fly forces a penguin to fail on an operation the caller was entitled to use.

```csharp
public abstract class Bird
{
    public abstract void Fly();
}

public class Penguin : Bird
{
    // We have to override 'Fly' but we really do not want to.
    public override void Fly()
    {
        throw new Exception("Penguins can't fly!");
        // This breaks the program!
    }
}
```

**Good:** Make the parent class more general, and only give flying abilities to birds that actually fly.

```csharp
public abstract class Bird
{
    // General bird things
}

public interface IFlyingBird
{
    void Fly();
}

public class Eagle : Bird, IFlyingBird
{
    public void Fly() { /* Flaps wings */ }
}

public class Penguin : Bird
{
    public void Swim() { /* Swims in water */ }
}
```

A caller that needs flight depends on `IFlyingBird`. A caller that needs only the shared behavior can accept either bird. Declaring `Bird` abstract controls construction. The smaller contract solves the substitution problem.

---

### **I - Interface Segregation Principle (ISP)**

Design each interface around the operations its clients actually need. Independent capabilities can be implemented separately or combined by a type that supports both.

**Bad:** A giant interface that forces a robot to eat.

```csharp
public interface IWorker
{
    void Work();
    void Eat();
}

public class RobotWorker : IWorker
{
    public void Work() { /* Builds cars */ }

    public void Eat()
    {
        // Robots don't eat! This is useless.
        throw new Exception("I only drink oil.");
    }
}
```

**Good:** Break the rules into smaller chunks.

```csharp
public interface IWorkable
{
    void Work();
}

public interface IFeedable
{
    void Eat();
}

public class RobotWorker : IWorkable
{
    public void Work() { /* Builds cars */ }
}

public class HumanWorker : IWorkable, IFeedable
{
    public void Work() { /* Writes code */ }
    public void Eat() { /* Eats a sandwich */ }
}
```

---

### **D - Dependency Inversion Principle (DIP)**

High-level policy and implementation details should both depend on a suitable abstraction. For example, the computer can depend on `IKeyboard` while a particular keyboard supplies the implementation. How the computer obtains that interface is a separate decision.

**Bad:** A computer that is permanently glued to a specific keyboard.

```csharp
public class MechanicalKeyboard
{
    public void Type() { /* Clack clack */ }
}

public class Computer
{
    private MechanicalKeyboard _keyboard;
    // Stuck with this exact keyboard

    public Computer()
    {
        _keyboard = new MechanicalKeyboard();
    }
}
```

**Good:** The computer just asks for *any* keyboard that follows the rules.

```csharp
public interface IKeyboard
{
    void Type();
}

public class MechanicalKeyboard : IKeyboard
{
    public void Type() { /* Clack clack */ }
}

public class Computer
{
    private IKeyboard _keyboard;

    // Now we can plug in ANY keyboard!
    public Computer(IKeyboard keyboard)
    {
        if (keyboard == null)
            throw new ArgumentNullException(nameof(keyboard));

        _keyboard = keyboard;
    }
}
```

#### Additional Dependency-Injection and Inversion Notes

The keyboard example shows how a caller can supply an implementation. We normally keep the choice close to the component that uses it. A Strategy Factory can return an interface selected from an enum. A component that needs a shared service can obtain its interface through a single accessor.

Constructor injection remains appropriate when the caller genuinely owns the dependency or its lifetime. Avoid passing a dependency through layers whose only involvement would be handing it to the next constructor.

## Don't Repeat Yourself (DRY)

A correction belongs in one place. A text search might catch two identical methods, yet miss the same rule expressed once in a factory and again inline in a recovery path. Compare what the code *decides* and what it *does*. The following example starts with repeated statements.

Here is what it looks like in C#.

### Duplicating a rule

In this example, the math for adding tax and printing the receipt is written out twice. If the tax rate changes from 8% to 10%, we have to remember to change it in both methods.

```csharp
public class Store
{
    public void BuyApple()
    {
        double price = 1.00;
        double tax = price * 0.08; // Calculating tax
        double total = price + tax;
        Console.WriteLine("Your total is: $" + total);
    }

    public void BuyBanana()
    {
        double price = 0.50;
        double tax = price * 0.08; // Calculating tax again!
        double total = price + tax;
        Console.WriteLine("Your total is: $" + total);
    }
}
```

### One policy, several callers

In this example the store applies one illustrative tax rate and rounds each item's tax to the nearest cent, with midpoints rounded away from zero. The calculation owns that rule. The store owns the receipt. The success flag distinguishes a failed calculation from a valid zero-price sale.

```csharp
internal static class Calculate
{
    private const decimal TaxRate = 0.08m;

    public static bool TryGetItemTotal(decimal price, out decimal total)
    {
        var result = false;
        total = 0m;

        if (price < 0m) return result;

        var tax = Math.Round(price * TaxRate, 2, MidpointRounding.AwayFromZero);
        if (price > decimal.MaxValue - tax) return result;

        total = price + tax;
        result = true;
        return result;
    }
}

public class Store
{
    public void BuyItem(string itemName, decimal price)
    {
        if (string.IsNullOrWhiteSpace(itemName)) return;

        if (!Calculate.TryGetItemTotal(price, out var total)) return;
        if (total < 0m) return;

        Console.WriteLine($"{itemName}: {total:C}");
    }

    public void Checkout()
    {
        BuyItem("Apple", 1.00m);
        BuyItem("Banana", 0.50m);
        BuyItem("Mango", 2.00m);
    }
}
```

Changing the example rate now affects every item. The separate calculation is also easy to test. An item priced at 1.00 totals 1.08, and an item priced at zero totals zero.

## Applying DRY to Avoid Doing the Same Thing in Multiple Places in the Code

The test is simple. If we change the rule tomorrow, how many independently maintained implementations will we have to correct? Even two small, tidy methods can fail that test. Repeated calls to one implementation are a sign that reuse is working.

When both calls are local, a private method may be sufficient. Across classes, expose the operation at the narrowest boundary both can reach. Choose a Singleton Service only when the lifetime and sharing requirements justify it. See [the algorithm-level rule](#the-lesser-single-responsibility-principle).

---

## A Synopsis of *Clean Code*

Robert C. Martin's *Clean Code: A Handbook of Agile Software Craftsmanship* emphasizes the experience of reading and changing code. At xyLOGIX we apply that idea through names that reveal intent, focused methods and explicit responsibilities.

### How we apply those ideas

Use names and structure to explain the ordinary path. Use XML documentation to state guarantees that the implementation alone cannot explain, including ownership, failure behavior, side effects and thread affinity. Keep those guarantees current when the code changes.

Choose a failure contract deliberately. A validation rejection, an expected lookup miss and an unavailable service can require different responses. A fallback is appropriate only when the caller can interpret it correctly.

---

## Applying SOLID and DRY

### 1. The "God Method" vs. SRP and DRY

Length and helper count are clues. Look for decisions that change independently. An orchestrator may direct several operations while still having a single job. Moving every decision into a private helper on the same class can leave too many responsibilities in that class.

**Bad.** The caller owns both the pay formula and the notification details.

The following method calculates pay and simulates delivery by printing a message. A second report that computes pay independently would duplicate the rule.

```csharp
public class PayrollManager
{
    public void ProcessEmployeePay(string employeeName, double hours, double rate)
    {
        // 1. Calculate Pay (Math)
        double totalPay = hours * rate;
        if (hours > 40)
        {
            totalPay += (hours - 40) * (rate * 0.5);
            // overtime
        }

        // 2. Format Message (Presentation)
        string message = $"Hello {employeeName}, your pay this week is ${totalPay}.";

        // 3. Send Email (Infrastructure)
        Console.WriteLine("Sending email: " + message);
    }
}

```

**Separate the calculation from notification.** The figures below are a sample policy. One week has a 40-hour threshold, and each hour above it earns an additional half of the base rate. Zero pay is a valid answer. Invalid inputs or an unrepresentable amount cause the calculation to fail.

```csharp
public interface IPayCalculator
{
    bool TryCalculateTotalPay(decimal hours, decimal rate, out decimal totalPay);
}

public sealed class PayCalculator : IPayCalculator
{
    private const decimal RegularHours = 40m;
    private const decimal OvertimePremium = 0.5m;

    private PayCalculator() { }

    public static IPayCalculator Instance { [DebuggerStepThrough] get; }
        = new PayCalculator();

    public bool TryCalculateTotalPay(decimal hours, decimal rate, out decimal totalPay)
    {
        var result = false;
        totalPay = 0m;

        if (hours < 0m) return result;
        if (rate < 0m) return result;

        try
        {
            var overtime = Math.Max(0m, hours - RegularHours);
            totalPay = hours * rate + overtime * rate * OvertimePremium;
            result = true;
        }
        catch (OverflowException ex)
        {
            // dump all the exception info to the log
            DebugUtils.LogException(ex);
        }

        return result;
    }
}

public static class GetPayCalculator
{
    [DebuggerStepThrough]
    public static IPayCalculator SoleInstance()
    {
        IPayCalculator result = PayCalculator.Instance;
        return result;
    }
}
```

The calculator validates the numeric inputs before using them. Here `false` means no amount is available. The caller must check the status before considering the output. In the sample policy, 42 hours at 10 yields 430. Zero hours succeeds with zero pay. A negative number of hours fails.

A notifier owns delivery. Its contract reports whether it accepted the message. The following caller obtains stable services through private interface properties. The notifier's implementation and accessor follow the repository's conventions and are omitted.

```csharp
public interface IEmailNotifier
{
    bool TrySendPayNotification(string employeeName, decimal totalPay);
}

public class PayrollManager
{
    private static IPayCalculator PayCalculator { [DebuggerStepThrough] get; }
        = GetPayCalculator.SoleInstance();

    private static IEmailNotifier EmailNotifier { [DebuggerStepThrough] get; }
        = GetEmailNotifier.SoleInstance();

    public bool TryNotifyEmployee(string employeeName, decimal hours, decimal rate)
    {
        var result = false;

        if (string.IsNullOrWhiteSpace(employeeName)) return result;
        if (PayCalculator == null) return result;
        if (EmailNotifier == null) return result;

        if (!PayCalculator.TryCalculateTotalPay(hours, rate, out var totalPay))
            return result;

        if (totalPay < 0m) return result;

        result = EmailNotifier.TrySendPayNotification(employeeName, totalPay);
        return result;
    }
}
```

The caller forwards the raw quantities to their validator without performing arithmetic first. It checks the returned status and amount before invoking the notifier. The notifier independently checks its own inputs. A second report can reuse the calculation without sending mail.

The example ends at message acceptance. It makes no claim about payroll execution or eventual delivery. If two channels must use the same message format, extract that formatting policy before duplicating it. For an ordered process with a shared runtime context and recovery rules, use the [workflow selection rules](#choosing-a-workflow).

The accessor isolates consumers from concrete construction. Check the direction of project references when placing it. An additional layer earns its place when it separates responsibilities or dependencies. It cannot fix a circular reference merely by adding an indirection.

---

### 2. The "Switch Statement of Doom" vs. OCP

A `switch` becomes a maintenance problem when the same dispatch decision spreads across consumers. A single factory mapping can keep that decision local.

**The Bad: Hardcoded Types (Violating OCP)**

Adding a `Contractor` would require changing this calculation and every copy of the same dispatch rule.

```csharp
public class EmployeeManager
{
    public double CalculateBonus(string employeeType, double baseSalary)
    {
        switch (employeeType)
        {
            case "Manager":
                return baseSalary * 0.20;
            case "Developer":
                return baseSalary * 0.10;
            default:
                return 0;
        }
    }
}
```

**The Good: Polymorphism (Following OCP)**

If the variation is just a percentage, treat it as data. The employee contract supplies the applicable rate and the shared algorithm applies it. Only introduce different strategies if the calculation itself varies.

```csharp
public interface IEmployee
{
    decimal BaseSalary { get; }
    decimal BonusRate { get; }
}

public class BonusCalculator
{
    public bool TryGetBonusFor(IEmployee employee, out decimal bonus)
    {
        var result = false;
        bonus = 0m;

        if (employee == null) return result;
        if (employee.BaseSalary < 0m) return result;
        if (employee.BonusRate < 0m) return result;
        if (employee.BonusRate > 1m) return result;

        bonus = employee.BaseSalary * employee.BonusRate;
        result = true;
        return result;
    }
}
```

Here `IEmployee` supplies a stable compensation snapshot, and the example permits a rate from zero through one. A manager at 0.20 and a developer at 0.10 use the same multiplication. A zero bonus is valid. For an invalid employee or rate the operation returns `false`. Ignore the output in that case. A new role with its own rate needs no new branch. A different formula, such as a tiered plan, is a candidate for a Strategy.

Keep the `switch` that maps an enum to an implementation in the Strategy Factory. The decision method that computes the enum may use ordinary conditionals. A new strategy can require a new factory case. This localized change keeps the mapping out of consuming classes and workflow units.

---

### 3. The "Liar Subclass" vs. LSP (Liskov Substitution Principle)

A client may rely on the obligations of the interface it receives. An implementation that throws `NotImplementedException` for an operation promised to work violates that expectation. Prefer separate contracts for genuinely different capabilities.

A defaults-only object may ignore assignments through an ordinary public setter **only when the interface contract permits that behavior** and the ignored write is harmless. Document this on the interface and implementation. If a caller is entitled to read back a value it just wrote, a no-op would violate the contract. Expose a narrower read-only interface or a write operation that reports the outcome.

---

### 4. The "Fat Interface" vs. ISP (Interface Segregation Principle)

Uncle Bob teaches that classes shouldn't be forced to depend on methods they do not use. "Fat interfaces" create unnecessary coupling and force developers to implement dummy methods (which causes the LSP violations mentioned above).

**The xyLOGIX Way:** This is why we advocate for small, highly cohesive interfaces for our "Singleton Services." If a class only needs to calculate pay, it shouldn't have to implement or know about a `SendEmail` method. We segregate our interfaces so that our classes are laser-focused. This ensures that our "Dependency Eversion" properties are unambiguous, and a developer reading the code immediately understands exactly what a service is capable of doing without wading through a swamp of unrelated methods.

---

### 5. "Dependency Eversion" vs. DIP (Dependency Inversion Principle)

High-level policy and low-level implementation meet at an abstraction. At xyLOGIX we call our usual way of obtaining that abstraction **Dependency Eversion**. A consumer can expose a private static, interface-typed property backed by `GetXxx.SoleInstance()`. Only the accessor needs to know which concrete singleton supplies the interface. When the implementation varies by request, [select a strategy](#selecting-a-strategy) for that request.

This arrangement keeps the path from the call site to the implementation easy to follow in the debugger. It also hides a dependency from the constructor signature. Make the acquisition point obvious, document the lifetime and exercise the actual acquisition and failure paths in tests. A getter-only property does not, by itself, make the service replaceable in a test.

Use an explicitly supplied interface when the consumer of the API must control the implementation. Dependency injection does not require a container. Our objection is to propagating a local choice through unrelated callers.

---

### Summary of Good vs. Bad in Clean Architecture

| Principle Focus | Bad Code (The "Swamp") | Good Code (Clean Architecture) |
| --- | --- | --- |
| **Naming** | `int d; // elapsed time in days` | `int elapsedTimeInDays;` |
| **Duplication (DRY)** | Copying/pasting logic across modules. | Abstracting shared logic into reusable utility methods or classes. |
| **Extensions (OCP)** | Repeating the same type switch in each consumer. | Keeping the mapping in one factory and extending the supported policies behind a stable interface. |
| **Dependencies (DIP)** | High-level business rules relying on specific SQL database classes. | High-level rules relying on a generic `IRepository` interface. |

---

## Fluent Programming

At xyLOGIX, we are big believers in Fluent Programming. Fluent interfaces utilize method chaining, usually by returning `this` or a narrow stage-specific builder interface, so construction and setup read like well-crafted English sentences.  The goal is to expose semantic intent while hiding repetitive constructor ordering and incidental mechanics.

However, we do not just "spray it everywhere." We reserve Fluent Programming for builders, configuration objects, setup pipelines, and other construction/configuration boundaries where it materially improves readability or maintainability.  A fluent abstraction may wrap a class that ships with the .NET Framework just as legitimately as it may wrap one of our own classes.  Framework ownership is not a reason to repeat opaque constructor argument lists throughout our codebase.

For example, a framework `DesignerActionPropertyItem` can be created through a fluent xyLOGIX factory whose stages name the constructor facts:

```csharp
var titlePropertyAction = MakeNewDesignerActionPropertyItem
    .ForMemberNamed(nameof(Title))
    .WithDisplayName(Resources.Action_Title)
    .InCategory(Resources.Category_Appearance)
    .WithDescription(Resources.Description_DarkHeader_Title);
```

The last meaningful member, `WithDescription(...)`, returns the completed `DesignerActionPropertyItem`.  Do not append a generic `.Build()` merely to announce that a builder was used.  The semantic final input is also the construction boundary.

Collection builders follow the same idea.  A genuinely parameterless collection/builder may begin with `FromScratch()`, intermediate `WithItem(...)` calls may accumulate items, and the final `AndFinalItem(...)` call returns the completed collection:

```csharp
var result = MakeNewDesignerActionItemCollection
    .FromScratch()
    .WithItem(appearanceHeader)
    .WithItem(titlePropertyAction)
    .WithItem(descriptionPropertyAction)
    .AndFinalItem(imagePropertyAction);
```

When several objects will ultimately be added to such a collection, build each object into its own descriptively named local variable first.  This makes breakpoints, watches, and debugging straightforward and avoids unreadable nested fluent chains.

Use `FromScratch()` only for a genuinely parameterless start. When the underlying object requires a meaningful constructor argument, name that argument in the first fluent operation. For a `DesignerActionMethodItem`, the final decision might be `WithDesignerVerbIncluded(...)`. That decision can return the finished item directly.

### A factory with a required input

A window wrapper needs a handle. In this example `ForWindowHandle(...)` is the first meaningful operation and completes the construction. The wrapper adapts the handle to `IWin32Window`.

```csharp
using System;
using System.Diagnostics;
using System.Windows.Forms;

namespace xyLOGIX.GUI.Windows.Wrappers.Interfaces
{
    /// <summary>
    /// Provides an existing window handle for use as a dialog owner.
    /// </summary>
    /// <remarks>
    /// The wrapper borrows the handle. Its lifetime is controlled by the code
    /// that owns the window. The wrapper never destroys the window.
    /// </remarks>
    public interface IWindowWrapper : IWin32Window
    {
        /// <summary>
        /// Gets the nonzero handle supplied at construction.
        /// </summary>
        /// <remarks>
        /// A nonzero value alone does not guarantee that the window still exists.
        /// </remarks>
        new IntPtr Handle { [DebuggerStepThrough] get; }
    }
}
```

The implementation stores the handle supplied at construction.

```csharp
using PostSharp.Patterns.Diagnostics;
using System;
using System.Diagnostics;
using xyLOGIX.GUI.Windows.Wrappers.Interfaces;

namespace xyLOGIX.GUI.Windows.Wrappers
{
    /// <summary>
    /// Wraps an <see cref="T:System.IntPtr" /> value, ostensibly representing a
    /// <c>HWND</c> window handle, with a C# object,
    /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.WindowWrapper" />, that implements
    /// the <see cref="T:System.Windows.Forms.IWin32Window" /> interface.
    /// </summary>
    /// <remarks>
    /// This class exists for the purpose of repackaging Win32 API
    /// <c>HWND</c> handle(s) as <see cref="T:System.Windows.Forms.IWin32Window" />
    /// instance(s), so that they can then be used to identify, e.g., the owner or
    /// parent window(s) of various form(s).
    /// <para />
    /// This class implements the
    /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.Interfaces.IWindowWrapper" />
    /// interface.
    /// </remarks>
    public class WindowWrapper : IWindowWrapper
    {
        /// <summary>
        /// Initializes <see langword="static" /> data or performs actions that need to be
        /// performed once only for the
        /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.WindowWrapper" /> class.
        /// </summary>
        /// <remarks>
        /// This constructor is called automatically prior to the first instance being
        /// created or before any <see langword="static" /> members are referenced.
        /// <para />
        /// We've decorated this constructor with the <c>[Log(AttributeExclude = true)]</c>
        /// attribute in order to simplify the logging output.
        /// </remarks>
        [Log(AttributeExclude = true)]
        static WindowWrapper() { }

        /// <summary>
        /// Creates a new instance of
        /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.WindowWrapper" /> for a borrowed handle.
        /// </summary>
        /// <param name="hWnd">
        /// (Required.) A <see cref="T:System.IntPtr" /> value that
        /// provides the window handle, i.e., the <c>HWND</c>, to be wrapped by this
        /// object.
        /// </param>
        /// <remarks>
        /// Rejects a zero handle. The caller is responsible for keeping the
        /// window alive for the entire operation. The factory also checks whether
        /// the window exists at the instant of construction.
        /// <para />
        /// We've decorated this constructor with the <c>[Log(AttributeExclude = true)]</c>
        /// attribute in order to simplify the logging output.
        /// </remarks>
        /// <exception cref="T:System.ArgumentException">
        /// The supplied handle is <see cref="F:System.IntPtr.Zero" />.
        /// </exception>
        [Log(AttributeExclude = true)]
        public WindowWrapper([NotLogged] IntPtr hWnd)
        {
            if (IntPtr.Zero.Equals(hWnd))
                throw new ArgumentException("A nonzero window handle is required.", nameof(hWnd));

            Handle = hWnd;
        }

        /// <summary>
        /// Gets a <see cref="T:System.IntPtr" /> value that represents the handle to the
        /// window represented by this object.
        /// </summary>
        /// <remarks>
        /// This get-only property captures a borrowed handle during construction.
        /// The wrapper does not extend the lifetime of the native window.
        /// </remarks>
        public IntPtr Handle { [DebuggerStepThrough] get; }
    }
}
```

The constructor requires a nonzero handle. It does not own the native window. The factory adds an instantaneous validity check. A window can be destroyed and its handle reused after that check. Use a known owner whose lifetime the UI thread can coordinate. Do not infer continued identity from `IsWindow`.

A Visual Studio extension, for example, can adapt a known IDE window handle to the `IWin32Window` contract expected by `ShowDialog`. Prefer an existing owner object when one is available.

We also have a `MakeNewWindowWrapper` factory (as the XML docs from above explain):

```csharp
using PostSharp.Patterns.Diagnostics;
using System;
using System.Diagnostics;
using System.Runtime.InteropServices;
using xyLOGIX.Core.Debug;
using xyLOGIX.GUI.Windows.Wrappers.Interfaces;

namespace xyLOGIX.GUI.Windows.Wrappers.Factories
{
    /// <summary>
    /// Creates new instances of objects that implement the
    /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.Interfaces.IWindowWrapper" />
    /// interface, and returns references to them.
    /// </summary>
    public static class MakeNewWindowWrapper
    {
        /// <summary>
        /// Initializes <see langword="static" /> data or performs actions that need to be
        /// performed once only for the
        /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.Factories.MakeNewWindowWrapper" />
        /// class.
        /// </summary>
        /// <remarks>
        /// This constructor is called automatically prior to the first instance being
        /// created or before any <see langword="static" /> members are referenced.
        /// <para />
        /// We've decorated this constructor with the <c>[Log(AttributeExclude = true)]</c>
        /// attribute in order to simplify the logging output.
        /// </remarks>
        [Log(AttributeExclude = true)]
        static MakeNewWindowWrapper() { }

        /// <summary>
        /// Creates a new instance of an object that implements the
        /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.Interfaces.IWindowWrapper" />
        /// interface for the specified window handle, and returns a reference to it.
        /// </summary>
        /// <param name="hWnd">
        /// (Required.) A <see cref="T:System.IntPtr" /> value that specifies the handle
        /// of the window, i.e., its <c>HWND</c>, that is to be wrapped.
        /// </param>
        /// <remarks>
        /// This method calls the <c>IsWindow</c> Win32 API function on the
        /// specified <paramref name="hWnd" /> to verify that it identifies an existing
        /// window before constructing the wrapper.
        /// <para />
        /// If the specified <paramref name="hWnd" /> is equal to
        /// <see cref="F:System.IntPtr.Zero" />, or if it does not identify an existing
        /// window, then this method returns a <see langword="null" /> reference.
        /// </remarks>
        /// <returns>
        /// Reference to an instance of an object that implements the
        /// <see cref="T:xyLOGIX.GUI.Windows.Wrappers.Interfaces.IWindowWrapper" />
        /// interface for the borrowed handle. If the handle is zero, the validity
        /// check fails or construction encounters a handled exception, then the
        /// method returns <see langword="null" />.
        /// </returns>
        [return: NotLogged]
        [DebuggerStepThrough]
        public static IWindowWrapper ForWindowHandle([NotLogged] IntPtr hWnd)
        {
            IWindowWrapper result = default;

            try
            {
                if (IntPtr.Zero.Equals(hWnd)) return result;
                if (!IsWindow(hWnd)) return result;

                result = new WindowWrapper(hWnd);
            }
            catch (Exception ex)
            {
                // dump all the exception info to the log
                DebugUtils.LogException(ex);

                result = default;
            }

            return result;
        }

        /// <summary>
        /// Determines whether the specified window handle identifies an existing window.
        /// </summary>
        /// <param name="hWnd">
        /// (Required.) A <see cref="T:System.IntPtr" /> value containing a handle to the
        /// window to be tested.
        /// </param>
        /// <remarks>
        /// This method is a P/Invoke wrapper around the <c>IsWindow</c> function exported
        /// by <c>user32.dll</c>.
        /// </remarks>
        /// <returns>
        /// <see langword="true" /> if the specified <paramref name="hWnd" /> identifies an
        /// existing window; <see langword="false" /> otherwise.
        /// </returns>
        [DllImport("user32.dll"), Log(AttributeExclude = true)]
        [return: MarshalAs(UnmanagedType.Bool)]
        private static extern bool IsWindow(IntPtr hWnd);
    }
}
```

Here the factory checks a native handle and can return null. For a dialog that requires a valid owner, check the factory result before displaying it. The caller in this excerpt runs on the owning UI thread.

```csharp
if (dialog == null) return;
if (dialog.IsDisposed) return;

var owner = MakeNewWindowWrapper.ForWindowHandle(myWindowHandle);
if (owner == null) return;

dialog.ShowDialog(owner);
```

There is no useful parameterless state for this wrapper. The checked factory call supplies the handle directly. In a subsystem with a separate [Win32 boundary](#nativewin32-workflow-boundaries), the native validation belongs behind that boundary.

The same rule applies when the thing being created is owned by the .NET Framework.  A `MakeNew...` abstraction is allowed to make framework construction fluent when doing so gives constructor parameters meaningful names, centralizes repeated construction knowledge, or makes maintenance easier.  Conversely, if a framework type needs only one obvious argument, a one-step factory such as `MakeNewDesignerActionHeaderItem.ForDisplayName(...)` can simply return the finished framework object without introducing a stateful builder.

Do not add a generic `Build()` member when the final semantic input can itself return the completed object.  A builder stage exists because another meaningful input still has to be supplied; once the last meaningful input has been supplied, return the thing being built.

### A factory with a parameterless start

A deterministic `FromScratch()` that only constructs a framework class or a straightforward builder around one can use an expression body. This PostSharp-enabled example meets the [construction exception](#trivial-fromscratch-construction-boundary).

```csharp
[return: NotLogged]
public static IDesignerActionItemCollectionBuilder FromScratch()
    => new DesignerActionItemCollectionBuilder();
```

Do not surround this shape with `try`/`catch`, do not manufacture a `result` variable, and do not use conditional access on the newly created builder.  Add defensive handling only when the factory actually performs validation, I/O, native/enabler work, callback execution, reflection, or another operation with a plausible recoverable failure mode.

## Functional Programming

We also strongly embrace Functional Programming (FP) paradigms, though strictly within the boundaries of C# 7.3 and our object-oriented architecture.

We favor pure functions where the answer depends only on the inputs. Keep mutable state local, make dependencies apparent and isolate effects such as opening a file or displaying a dialog. Choose eager or deferred evaluation according to when the work and any failures should occur.

A `static` action class can be a **doer** at the end of the call path, such as `Calculate` returning a value. It can also be a **hinge**, a narrow entry point that lets one subsystem reach another through an interface. The hinge delegates to the owner. It has no reason to acquire a second copy of the owner's algorithm or mutable state. A static method that writes a file still has a side effect.

We combine this with our "Shift-Left" approach:

1. **Eager Returns:** Validate inputs immediately upon method entry and return eagerly through the method's controlled `result` variable when they fail.
2. **No Unnecessary State:** Use `var` and `out var`, and avoid reassigning variables where possible.
3. **Pattern Matching & Exclusions:** Use C# features to write concise, predictable logic, focusing on gating logic that EXCLUDES cases we DO NOT want, rather than deeply nesting `if` statements for the cases we DO want.
4. **Discards.** Use `out _` for an output the caller genuinely does not need. Check the success value if it governs the next action. Discarding a task does not supervise its exceptions or its lifetime.

A useful test for a decision function is whether the same inputs give the same answer without requiring a UI, a live service or shared mutable state.

### Sidebar: Using Functional Programming in Algorithms

A decision function can compute a selector without constructing anything. A factory then maps that selector to an implementation. Here a simple product factory illustrates the same division of labor we use when selecting an executable strategy.

```csharp
public enum BalloonColor
{
    Blue,
    Green,
    Indigo,
    Orange,
    Red,
    Violet,
    Yellow,
    Unknown = -1
}

public static class MakeNewBalloon
{
    public static IBalloon HavingColor(BalloonColor color)
    {
        IBalloon result = default;

        switch (color)
        {
            case BalloonColor.Blue:
                result = MakeNewBlueBalloon.FromScratch();
                break;

            case BalloonColor.Green:
                result = MakeNewGreenBalloon.FromScratch();
                break;

            case BalloonColor.Indigo:
                result = MakeNewIndigoBalloon.FromScratch();
                break;

            case BalloonColor.Orange:
                result = MakeNewOrangeBalloon.FromScratch();
                break;

            case BalloonColor.Red:
                result = MakeNewRedBalloon.FromScratch();
                break;

            case BalloonColor.Violet:
                result = MakeNewVioletBalloon.FromScratch();
                break;

            case BalloonColor.Yellow:
                result = MakeNewYellowBalloon.FromScratch();
                break;

            default:
                return result;
        }

        return result;
    }
}
```

Suppose Krusty the Clown hands out balloons at the state fair. The fair accepts positive ages in whole years. Ages 1–4 get orange, 5–7 red, 8–12 green, 13 yellow and over 13 blue. The factory knows how to make each balloon. Who should know the fair's age policy?

**Bad**

```csharp
public class KrustyTheClown
{
    public void GiveThatKidABalloon(int age)
    {
        var color = BalloonColor.Yellow;

        if (age <= 0)
            color = BalloonColor.Unknown;
        else if (age > 13)
            color = BalloonColor.Blue;
        else if (age >= 8 && age < 13)
        {
            color = BalloonColor.Green;
        }
        else if (age >= 5 && age < 8)
        {
            color = BalloonColor.Red;
        }
        else if (age < 5)
        {
            color = BalloonColor.Orange;
        }

        if (BalloonColor.Unknown.Equals(color))
            return;

        var balloon = MakeNewBalloon.HavingColor(color);

        if (balloon == null) return;

        /* Hand the balloon to the child. */
    }
}
```

A second booth would need to reproduce that age table. A change to the boundary between green and yellow would then depend on finding both booths.

Give the decision to `WorkOut.TheCorrectBalloonColorForChildsAge`. We also use names such as `Determine`, `Ascertain` and `Resolve` when they read naturally at the call site.

```csharp
public static class WorkOut
{
    public static BalloonColor TheCorrectBalloonColorForChildsAge(int age)
    {
        var result = BalloonColor.Unknown;

        if (age <= 0)
            return result;

        result = BalloonColor.Yellow;

        if (age > 13)
            result = BalloonColor.Blue;
        else if (age >= 8 && age < 13)
        {
            result = BalloonColor.Green;
        }
        else if (age >= 5 && age < 8)
        {
            result = BalloonColor.Red;
        }
        else if (age < 5)
        {
            result = BalloonColor.Orange;
        }

        return result;
    }
}
```

Then, in the client, we call:

```csharp
public class KrustyTheClown
{
    public void GiveThatKidABalloon(int theKidsAge)
    {
        if (theKidsAge <= 0) return;

        var color = WorkOut.TheCorrectBalloonColorForChildsAge(theKidsAge);

        if (!BalloonColorValidator.IsValid(color)) return;

        var balloon = MakeNewBalloon.HavingColor(color);

        if (balloon == null) return;

        /* Hand the balloon to the child. */
    }
}
```

The age policy returns `BalloonColor.Unknown` for an unusable age. The caller's validator rejects that sentinel and undefined values. The validator and individual color creators are omitted here. The factory also protects its own boundary through its `default` case. The caller checks the balloon before using it.

To test a change in the age rule, try 12, 13 and 14. Only the decision function knows why those ages currently yield green, yellow and blue. To change how a blue balloon is made, change the blue creator. A second booth can use both operations unchanged.

---

## Direct Property Access and Deliberate Snapshots

Read a stable property directly. A local such as `var currentClientSession = CurrentClientSession;` needs a reason beyond shortening the spelling. The [snapshot exceptions](#when-a-snapshot-is-required) apply when identity, consistency or cost matters.

### When to read a property directly

* **Keep the source visible.** A reader can see which property supplies the answer.
* **Choose the instant deliberately.** A fresh read answers a question about the current state. Two reads can yield different objects.
* **Measure hot paths.** Getter cost depends on its implementation. `DebuggerStepThrough` affects stepping in the debugger and provides no guarantee about inlining.

### Direct access for one observation

Here the only question is whether a session is present. With a stable getter, a local variable holding the same reference would add nothing. This fragment starts with `result` already declared. If the session is present, the next stage still needs to choose an approach.

```csharp
result = SessionLoggerFetchApproach.FetchLegacyLogger;

if (CurrentClientSession == null)
{
    System.Diagnostics.Debug.WriteLine(
        "No client session is available. Using the legacy logger."
    );

    return result;
}

result = SessionLoggerFetchApproach.Unknown;
```

The eager return carries the provisional choice. Restoring `Unknown` on the other path prevents the provisional choice from becoming an accidental answer. When a later instruction must operate on the very session that passed the check, the snapshot rule below applies.

### When a snapshot is required

Use a local when an operation must validate and use the **same instance**, when several values must come from one consistent observation, or when repeating an expensive or effectful getter would change the behavior or the cost materially. Explain why the snapshot matters. Capture it under the owner's synchronization or on the owning thread. A reference alone does not freeze an object's contents or protect it from disposal.

Sometimes we deliberately need **two observations**. In `Process.CommandLine`, checking `Directory.Exists` on the proposed root tells us whether to offer it to the setter. Checking the root read back from the property tells us whether the value actually retained is usable at that later instant. The setter may normalize or reject a value. Another thread may change the setting. The directory itself can disappear.

Keep both checks when both questions matter. A successful existence check cannot guarantee a later open. Coordinate shared updates where necessary and handle failure at the operation that uses the directory.

## Always Code to an Interface

**Depend on the smallest useful contract.** Expose services, policies, workflow units and strategies through C# interfaces wherever practical. The factory knows how to acquire the implementation. The consumer knows which capability it needs.

Use concrete `System.Windows.Forms` and `System.Drawing` objects directly where the UI requires them. Keep them within the presentation boundary. A presenter or business service can still depend on an interface describing what the view must do.

A static action can provide the entry point to an interface-backed service. A private helper with no independent contract does not need an interface of its own.

For a reusable Form, keep the Windows Forms types inside the View and expose the [dialog contract](#dialog-contracts-and-lifecycle) to its callers. A builder can likewise return the concrete framework object a platform API requires.

### Implement Interface Members as Ordinary Public Members

xyLOGIX never uses C# explicit interface implementation. Do not write members such as `string IFoo.Name`, `void IFoo.DoWork()`, or another interface-qualified implementation. A class fulfills an interface through ordinary public methods, properties, and events whose signatures satisfy the contract.

If two interfaces create a naming or signature collision that C# would ordinarily resolve with explicit interface implementation, treat that collision as an architectural signal. Redesign, split, or rename the interfaces or the implementing types so that the implementation can remain an ordinary public API. Do not hide competing behaviors behind interface-qualified members.

This prohibition is independent of whether C# permits explicit interface implementation. The language feature exists, but it is not part of the xyLOGIX coding style. Interface and implementation documentation should describe the same public semantic contract without requiring a caller to cast to a particular interface merely to reach a hidden implementation member.

**The Bad: Tightly Coupled Concrete Types**

```csharp
public class ReportGenerator
{
    // BAD: We are welded to the concrete LocalDiskWriter class.
    private LocalDiskWriter _writer = new LocalDiskWriter();

    public void GenerateAndSave()
    {
        var data = "Confidential Financial Data";
        _writer.SaveText(data);
        // If we suddenly need to save to Azure Blob Storage, we have to rewrite this entire class!
    }
}

```

**The xyLOGIX Way (Good): Coding to an Interface**

We declare an `IReportWriter` interface, and the `ReportGenerator` relies strictly on that. Notice how we use our Dependency Eversion pattern here:

```csharp
public interface IReportWriter
{
    void SaveText(string text);
}

public class LocalDiskWriter : IReportWriter
{
    private LocalDiskWriter() { }

    public static IReportWriter Instance { [DebuggerStepThrough] get; } = new LocalDiskWriter();

    public void SaveText(string text)
    {
        if (string.IsNullOrWhiteSpace(text)) return;

        /* saves to C:\ drive */
    }
}

public static class GetReportWriter
{
    [DebuggerStepThrough]
    [return: NotLogged]
    public static IReportWriter SoleInstance()
    {
        IReportWriter result = LocalDiskWriter.Instance;
        return result;
    }
}

public class ReportGenerator
{
    // GOOD: We rely ONLY on the interface contract.
    private static IReportWriter Writer
    {
        [DebuggerStepThrough]
        get;
    } = GetReportWriter.SoleInstance();

    public void GenerateAndSave()
    {
        if (Writer == null) return;

        var data = "Confidential Financial Data";
        Writer.SaveText(data);
        // The writer factory owns the choice of implementation.
    }
}

```

The generator knows what to save. The writer knows how to persist it. The accessor chooses the writer.

---

## The Single Responsibility Principle (SRP) at Every Level

We review the file, the class, the method or property, and the algorithm. The first three identify where a responsibility lives. The fourth asks whether the same knowledge has quietly acquired two owners. We apply the same reasoning across module boundaries.

### 1. The File Level

Keep one top-level type per hand-written C# type file. A partial Form can have several source files, each contributing to that same type. Keep the Designer and resource files grouped with their Form. Assembly metadata files such as `AssemblyInfo.cs` need no artificial type, and generated files retain the structure required by their generator.

* **Bad:** Putting `IWindowFinder`, `WindowFinder`, and `WindowEnumCallbackDelegate` all in `WindowFinder.cs`.
* **Good:** `IWindowFinder.cs` contains only the interface. `WindowFinder.cs` contains only the concrete class. `WindowEnumCallbackDelegate.cs` contains only the delegate.

### 2. The Class Level

**The Rule:** A class should have only one reason to change. It should represent a single cohesive concept or responsibility.

The word *and* is a useful prompt. Retrieving user data and choosing its screen format answer to different policies. An orchestrator can legitimately call several components. Its one responsibility is to govern the workflow.

* **Bad:** A `MainForm` that handles button clicks, directly queries the SQL database, and parses JSON strings.
* **Good:** A `MainForm` that handles UI layout, a `GetUserData` action class that queries the database, and a `ParseJson` action class that handles the strings. The form delegates all non-UI work to dedicated singleton services and action classes.

### 3. The Method and Property Level

**The Rule:** A method should perform one discrete action. A property should expose one discrete piece of state.

If a method validates a record, looks up an account and persists a change, name each independent algorithm. Keep the order and the conditions for continuing in the workflow. Let each component own the work it performs.

We heavily utilize our "Shift-Left" approach and eager returns to keep methods strictly focused on their happy-path responsibility, rather than getting bogged down in nested `if` statements.

**Bad (Method doing too much):**

```csharp
public bool ProcessData(string input)
{
    if (!string.IsNullOrWhiteSpace(input))
    {
        var sanitized = input.Trim().ToLowerInvariant();
        if (sanitized.Length > 5)
        {
            return ExecuteProcessing(sanitized);
        }
        else
        {
            return false;
        }
    }
    return false;
}
```

**Good (Shift-Left, Eager Returns, Single Responsibility):**

```csharp
[return: NotLogged]
public bool ProcessData([NotLogged] string input)
{
    var result = false;

    try
    {
        if (string.IsNullOrWhiteSpace(input)) return result;

        var sanitized = SanitizeInput(input);
        if (string.IsNullOrWhiteSpace(sanitized)) return result;
        if (sanitized.Length <= 5) return result;

        /*
         * Base our report of success (returning TRUE) on the success
         * of the call to ExecuteProcessing, below.
         */

        result = ExecuteProcessing(sanitized);
    }
    catch (Exception ex)
    {
        // dump all the exception info to the log
        DebugUtils.LogException(ex);
        result = false;
    }

    return result;
}

[return: NotLogged]
private string SanitizeInput([NotLogged] string input)
{
    var result = string.Empty;

    if (string.IsNullOrWhiteSpace(input)) return result;

    result = input.Trim().ToLowerInvariant();

    return result;
}
```

If the sanitization rule changes, `SanitizeInput` is the place to change it. Now look beyond the method. Does another class implement the same rule?

### 4. The Algorithm Level

#### The Lesser Single Responsibility Principle

At xyLOGIX we use *Lesser* to describe the size of the unit under review. An algorithm may occupy six lines in the middle of a method. It can still embody a rule that the entire product must apply consistently.

**If we discover a defect in this algorithm, where else would we have to make the same correction?**

That question catches a problem that a class-by-class review can miss. Two classes may each have a clear purpose, each may delegate to a well-named private method, and both private methods may still implement the same recovery policy. SRP tells us to identify the responsibility. DRY tells us to give that knowledge one authoritative home.

1. **First use.** Keep the algorithm local if it belongs there. Search for an existing owner before writing it. We need no speculative framework for a hypothetical second caller.
2. **Second use.** Stop before copying. Call the existing owner. If the first implementation is embedded in its caller, extract it and route *both* callers through the new boundary in the same change.
3. **Every subsequent use.** Reuse the operation. Search other overloads, other classes, error paths and sibling projects for equivalent instructions, including direct calls that bypass the owner.
4. **When a rule changes.** Correct it at its source. Test the owner and the paths by which each consumer reaches it. A caller changes only when its own decision or contract changes.

Compare required inputs, decisions, intermediate steps, outputs, effects, failure behavior and ownership of resources. Extract shared setup and recovery along with the happy path when all three belong to one policy. Similar syntax is weak evidence. Two departments may use the same percentage today and have independent authority to change it tomorrow. Conversely, an inline branch and a ten-line helper may encode exactly the same decision.

The caller owns **when** to ask. The operation owns **how** to answer. A caller may still reject an invalid argument, test a returned reference or choose what to do when the operation fails. The same guard at two real boundaries protects two separate uses.

#### The parser fallback

In `LINQPad.CommandLine`, `Parse` and `CommandLineParserOrchestrator` both need default command-line information. Formerly each knew how to obtain a factory and recover a default. Moving the private helper in only one class would have left another implementation to maintain. Looking for the helper's name alone would also have missed direct factory calls.

**Read the arrows as calls.** The façade is `Parse`, the orchestrator is `CommandLineParserOrchestrator`, the creator is `DefaultCommandLineInfoCreator` and the factory is `CommandLineInfoFactory`. The two routes converge whenever either caller needs a default. An invocation follows only the branches it needs.

```mermaid
flowchart TB
    P["Parse"] --> O["Orchestrator"]
    P --> C["Default creator"]
    O --> C
    C --> F["Info factory"]
```

| Owner | Decision or action |
| --- | --- |
| `Parse` | Interpret the overload and callback contract. Select the ordinary or silent route. Request a default if parsing cannot start at this boundary. |
| `CommandLineParserOrchestrator` | Coordinate parser configuration and execution. Decide whether to keep the initial object, return the parsed object or request a fresh fallback. |
| `DefaultCommandLineInfoCreator` | Obtain the appropriate `ICommandLineInfoFactory`, handle unavailable service or creation failure, and forward the proposed root and validation policy. |
| `CommandLineInfoFactory` | Construct a fresh `TCommandLineInfo` and apply the root-directory assignment rules. A failed assignment can leave a usable new object. |

Here is the entire request at a caller that has decided to recover. The silent path uses `CreateSilent<TCommandLineInfo>` with the same arguments.

```csharp
result = DefaultCommandLineInfoCreator.Create<TCommandLineInfo>(
    defaultRootDir, validateDefaultRootDirectory
);

if (result == null) return result;
```

In the refactored source there are **fourteen requests** for defaults, eight in `Parse` and six in the orchestrator. Each caller has an equal split between ordinary and silent paths. The creator has separate synchronized paths for lazy acquisition, both leading to the same `CommandLineInfoFactory.Instance`. The factory reference can be shared. Each successful request creates a fresh result. The count describes this implementation, while the ownership rule survives changes in that count.

| Situation to exercise in both modes | Required observation |
| --- | --- |
| No arguments or a missing required generic callback | Do not parse. Return the default created for that path, if available. |
| Configuration declines, the parser or parse result is missing or the parse supplies no object | Keep the initial default. Do not create a second object merely because an intermediate result was absent. |
| Parser succeeds and supplies an object | Return `parser.Object`. |
| Parser reports errors or an exception reaches the parser's recovery boundary | Request a fresh fallback. Discard any partially populated parse result. |
| A proposed explicit root fails validation | Preserve the initialized root. The implicit default follows its own assignment policy. |
| The factory is unavailable or construction fails | Respect the documented null outcome. Do not dereference it. |
| Two requests overlap, one silent | No mutable result is shared. The silent request emits no diagnostics, including during first access. |

`MakeNewCommandLineInfo.FromScratch()` has a separate construction contract. The fact that it can yield the same type is insufficient reason to divert it through parser recovery.

#### Choosing an owner

| Circumstance | Smallest useful owner |
| --- | --- |
| Both callers are in one class | A focused private method. |
| Several components need a stateless transformation | An accessible action class with a fluent method, such as `WorkOut.TheCorrectBalloonColorForChildsAge(…)`. |
| Two subsystems need a narrow point of contact | A static action that obtains an interface and delegates to the responsible component. |
| The operation must maintain shared state for the service lifetime | An interface-backed, synchronized Singleton Service obtained through a static action such as `GetXxx.SoleInstance()`. |
| State belongs to one request, run, batch or record | A context with that lifetime, passed only to components that need it. |

One authoritative implementation can run a thousand times concurrently with a thousand independent contexts. Reading a setting need not give the reader ownership of the setting. Let the settings service own it. When consistency across several decisions matters, obtain one coherent snapshot for the operation.

For example, if two imports share one synchronized catalog service, each still owns its own input rows, pending writes and cancellation state. Cancelling one import must leave the other free to finish.

Keep a singleton's construction, publication, mutation and disposal rules explicit. Protect the entire state transition that must be atomic. Do not invoke a caller's callback, display a dialog or wait for external work while holding the state lock. Recheck assumptions before committing results obtained outside the lock.

#### Selecting a strategy

A second caller sometimes needs one part of the algorithm to vary. First separate data from behavior. A different root path is an argument. A different way to *resolve* that path may be a Strategy. Keep the invariant sequence in one place. Give each independent policy its own implementation of the same interface.

Our preferred call path is easy to follow from the top down in the debugger.

1. **Determine.** A method such as `Determine.TheApproachToUse()` evaluates the relevant conditions and returns a typed enum. It owns the decision table.
2. **Validate.** Handle `Unknown` and out-of-range values according to the selection contract. Never silently turn an invalid value into the first strategy.
3. **Obtain.** A Strategy Factory maps a supported enum value to an interface. It need not re-evaluate the conditions that produced the selector.
4. **Execute.** Check the returned reference, call the strategy, check its status and validate its output before using it.

For root resolution, `Ascertain.TheCorrectRootDirectoryResolutionApproach` considers the command-line information and the prompt setting. `GetRootDirectoryResolver.ForApproach(approach)` supplies an `IRootDirectoryResolver`. The selected implementation performs `Resolve(cmdInfo, settings, out var rootDirectoryPath)`. A usable path must still pass the checks appropriate to the operation that consumes it.

A change in *when to prompt* belongs in the decision. A change in *how the dialog works* belongs in the resolver or its UI component. Adding another resolver changes the relevant selector, mapping and implementation. Existing callers that rely on the same contract can remain untouched.

When several algorithms must run, selection alone is insufficient. Use the [workflow's completion rule](#choosing-a-workflow) to decide how to compose them.

---

## Loose Coupling and Separation of Concerns (SoC)

At xyLOGIX, we build systems that are meant to last. To do that, we must strictly enforce two related ideas: **Loose Coupling** and **Separation of Concerns (SoC)**.

Think of a professional restaurant. The waiter takes your order and brings you your food. The chef stays in the kitchen, chops the vegetables, and cooks the meal. The waiter doesn't cook, and the chef doesn't talk to the customers. They have a **Separation of Concerns**—they each have a specific, separate job.

Because they have separate jobs, they are **Loosely Coupled**. If the restaurant hires a new chef, the waiter doesn't have to learn a new way to talk to the customers. They just hand the ticket to the new chef.

In software, if your user interface (the Windows Form) talks directly to your SQL database, your waiter is cooking the food. If you change your database, your UI breaks. This is a nightmare to test and maintain.

### The Solution: Model-View-Presenter (MVP)

To achieve Loose Coupling and SoC in Windows Forms, we use the **Model-View-Presenter (MVP)** pattern.

1. **The Model:** The data and the database rules (the Chef).
2. **The View:** The Windows Form itself. It only handles displaying things and clicking buttons (the Waiter).
3. **The Presenter:** The middleman. It listens to the View, talks to the Model, and tells the View exactly what to show (the Kitchen Expediter).

The Golden Rule of MVP: **The View never talks to the Database, and the Presenter never touches WinForms UI controls.**

### The Bad Way: The "Code-Behind" Swamp

This counterexample puts the control, query and binding logic in one button handler. A change in the data source now requires editing a Form.

```csharp
public partial class MainWindow : Form
{
    // BAD: The form is talking directly to the database!
    private void searchButton_Click(object sender, EventArgs e)
    {
        string term = searchTextBox.Text;
        using (var conn = new SqlConnection("MyConnectionString"))
        {
            var cmd = new SqlCommand($"SELECT * FROM Users WHERE Name LIKE '%{term}%'", conn);
            // ... reading data and filling the grid ...
        }
    }
}
```

### The xyLOGIX Way: Clean MVP with Dependency Eversion

First, we define an interface for our View. The Presenter will *only* talk to this interface, never to the physical form controls.

```csharp
public interface IMainWindow
{
    // The View promises to provide the search term
    string SearchTerm { [DebuggerStepThrough] get; }

    // The View promises to display a list of users when asked
    void DisplayUsers(IEnumerable<User> users);

    // The View promises to tell us when the user wants to search
    event EventHandler SearchRequested;
}
```

The [presenter](#the-presenter-coordinates-the-search) subscribes to `SearchRequested` and obtains `IUserRepository` through the standard accessor. The Form owns its presenter for the lifetime of this view. Keep `InitializePresenter` and the `Presenter` property in `MainWindow.Presenter.cs`. The excerpt gathers the hand-written members for readability. The [Designer and resource files](#mandatory-form-source-family-triplet) remain separate.

```csharp
public partial class MainWindow : DarkForm, IMainWindow
{
    // The property holding the Presenter
    private MainWindowPresenter Presenter
    {
        [DebuggerStepThrough]
        get;
        [DebuggerStepThrough]
        set;
    }

    public MainWindow()
    {
        InitializeComponent();
        InitializePresenter(); // Hook up the Presenter
    }

    private void InitializePresenter()
    {
        Presenter = new MainWindowPresenter(this);
    }

    // --- Implementing the IMainWindow Interface ---

    public string SearchTerm
    {
        [DebuggerStepThrough]
        get
        {
            if (searchTextBox == null) return string.Empty;
            if (searchTextBox.IsDisposed) return string.Empty;

            return searchTextBox.Text;
        }
    }

    public void DisplayUsers(IEnumerable<User> users)
    {
        if (users == null) return;
        if (usersDataGridView == null) return;
        if (usersDataGridView.IsDisposed) return;

        usersDataGridView.DataSource = users as System.Collections.IList ?? users.ToList();
    }

    public event EventHandler SearchRequested;

    protected virtual void OnSearchRequested(EventArgs e)
        => SearchRequested?.Invoke(this, e);

    private void searchButton_Click(object sender, EventArgs e)
    {
        OnSearchRequested(EventArgs.Empty);
    }
}
```

### Who owns a search request

The grid needs a bindable list. The View reuses a result that implements `IList` and otherwise materializes the sequence once for binding. The repository completes all database work before handing off the result.

* **The View** raises `SearchRequested`, exposes `SearchTerm` and binds the rows it receives through `DisplayUsers`.
* **The Presenter** subscribes to `SearchRequested`, reads the term and passes the search result to `DisplayUsers`. It works entirely through the View and repository interfaces.
* **The repository** executes the query and converts the rows into `User` objects.

The Form and its presenter can keep the same contracts when the repository changes. A presenter test can drive a search through `IMainWindow` and observe the displayed results. If the view can outlive a presenter, detach the old presenter before replacing it.

The following handoff uses the xyLOGIX search contract. A caller always receives a sequence. With nothing to display the View clears the grid, regardless of why the result is empty.

---

## Deep Dive: The Presenter and The Model

To fully grasp the power of the Model-View-Presenter (MVP) pattern and how it enforces Loose Coupling, we must examine the other two legs of the tripod: The Presenter and The Model.

If the View (the Windows Form) is the Waiter, the Presenter is the Kitchen Expediter, and the Model is the Chef cooking the meal from the raw ingredients (the database).

### The presenter coordinates the search

The Presenter's entire reason for existence is to keep the View and the Model from ever meeting.

**The Golden Rule of the Presenter:** A Presenter class must **never** contain `using System.Windows.Forms;`. It must never know about a `TextBox`, a `Button`, or a `DataGridView`.

The presenter listens through the View interface. It passes the search term to the repository and hands the result to the View. The View owns binding and UI thread affinity.

This example uses a synchronous repository to illustrate the contract. When a query can block the UI, apply the [UI thread rules](#windows-forms-thread-ownership) to the data retrieval and the return to the View. The examples assume that `DebugUtils.LogException` handles its own output failures. Test that a failed diagnostic write leaves the promised empty result intact.

```csharp
using PostSharp.Patterns.Diagnostics;
using System;
using System.Collections.Generic;
using xyLOGIX.App.Models;
using xyLOGIX.App.Models.Factories;
using System.Linq;
using xyLOGIX.Core.Debug;

namespace xyLOGIX.App.Presenters
{
    public class MainWindowPresenter
    {
        private readonly IMainWindow _view;

        [Log(AttributeExclude = true)]
        public MainWindowPresenter([NotLogged] IMainWindow view)
        {
            _view = view ?? throw new ArgumentNullException(nameof(view));

            // Subscribe to the View's events
            _view.SearchRequested += HandleSearchRequested;
        }

        private void HandleSearchRequested(
            [NotLogged] object sender,
            [NotLogged] EventArgs e
        )
        {
            var users = FindUsers(_view.SearchTerm);
            _view.DisplayUsers(users);
        }

        /// <summary>
        /// Obtains the rows to display for one search request.
        /// </summary>
        /// <param name="term">
        /// (Required.) A <see cref="T:System.String" /> supplied by the View.
        /// </param>
        /// <returns>
        /// A non-null sequence of matching users. Invalid input, missing
        /// configuration, an unavailable repository, no matches and handled
        /// failures all yield an empty sequence.
        /// </returns>
        [return: NotLogged]
        private static IEnumerable<User> FindUsers([NotLogged] string term)
        {
            var result = Enumerable.Empty<User>();

            try
            {
                if (string.IsNullOrWhiteSpace(term)) return result;

                var userRepository = GetUserRepository.SoleInstance();
                if (userRepository == null) return result;

                var users = userRepository.GetUsers(term);
                if (users == null) return result;

                result = users;
            }
            catch (Exception ex)
            {
                // dump all the exception info to the log
                DebugUtils.LogException(ex);

                result = Enumerable.Empty<User>();
            }

            return result;
        }
    }
}
```

Obtain the repository inside the `try` block, after the blank-input check. That puts acquisition and the query under the same recovery policy. A test View can raise `SearchRequested` with a blank term and verify that `DisplayUsers` receives an empty sequence. Verify separately that the factory was never called.

### The Model: The Data Access Layer

The repository owns the query, projection, diagnostics and lifetime of its database resources. At xyLOGIX a collection query returns an **empty sequence** both when a successful search has no matches and when the query handles a failure. An empty result tells the caller only that there are no rows to display.

Each component reports the exceptions it handles on the ordinary path. A silent counterpart would return the same empty result without writing diagnostics. The presenter passes the sequence to `DisplayUsers`. The View binds it, clearing stale rows when the sequence is empty. An empty sequence alone justifies neither an error dialog nor a decision that requires proof of success.

```csharp
using PostSharp.Patterns.Diagnostics;
using System.Collections.Generic;
using System.Diagnostics;

namespace xyLOGIX.App.Models
{
    // The POCO
    public class User
    {
        public int Id { [DebuggerStepThrough] get; [DebuggerStepThrough] set; }
        public string Name { [DebuggerStepThrough] get; [DebuggerStepThrough] set; }
    }

    // The Interface Contract
    public interface IUserRepository
    {
        /// <summary>
        /// Finds users whose names contain the supplied literal search text.
        /// </summary>
        /// <param name="term">
        /// (Required.) A <see cref="T:System.String" /> containing nonblank
        /// search text of at most 200 UTF-16 code units.
        /// </param>
        /// <remarks>
        /// Complete retrieval before returning. Enumerating the result must
        /// require no database access. The ordinary path reports handled
        /// exceptions. An empty sequence alone cannot establish success.
        /// </remarks>
        /// <returns>
        /// A non-null sequence of matching users ordered by user ID.
        /// Invalid input, missing connection settings, no matches and handled
        /// failures all produce an empty sequence. If retrieval fails, the
        /// repository discards any rows already read.
        /// </returns>
        [return: NotLogged]
        IEnumerable<User> GetUsers([NotLogged] string term);
    }
}
```

The query below uses `CHARINDEX` to search for a literal substring using the database collation. Characters such as `%` and `_` are ordinary search text here. A SQL `LIKE` pattern would give them wildcard meaning even with a bound parameter. The sample schema uses non-null `Id` and `Name` columns. The search contract permits up to 200 UTF-16 code units in a term.

```csharp
using PostSharp.Patterns.Diagnostics;
using System;
using System.Collections.Generic;
using System.Data.SqlClient;
using System.Diagnostics;
using System.Linq;
using xyLOGIX.Core.Debug;

namespace xyLOGIX.App.Models
{
    public class SqlUserRepository : IUserRepository
    {
        private const int MaximumSearchLength = 200;

        public static IUserRepository Instance { [DebuggerStepThrough] get; }
            = new SqlUserRepository();

        [Log(AttributeExclude = true)]
        private SqlUserRepository() { }

        /// <summary>
        /// Retrieves all matching users before closing the database reader.
        /// </summary>
        /// <param name="term">
        /// (Required.) A <see cref="T:System.String" /> containing nonblank
        /// search text of at most 200 UTF-16 code units.
        /// </param>
        /// <remarks>
        /// The repository closes the reader and connection before returning.
        /// It reports handled exceptions through the ordinary diagnostic path.
        /// Enumeration performs no further database access.
        /// </remarks>
        /// <returns>
        /// A non-null sequence of matching users ordered by user ID.
        /// Invalid input, missing connection settings, no matches and handled
        /// failures all produce an empty sequence. If retrieval fails, the
        /// repository discards any rows already read.
        /// </returns>
        [return: NotLogged]
        public IEnumerable<User> GetUsers([NotLogged] string term)
        {
            var result = Enumerable.Empty<User>();

            try
            {
                // Validate the query before opening a connection.
                if (string.IsNullOrWhiteSpace(term)) return result;
                if (term.Length > MaximumSearchLength) return result;

                // Validate the same settings value used to open the connection.
                var connectionString = DbConfig.ConnectionString;
                if (string.IsNullOrWhiteSpace(connectionString)) return result;

                var users = new List<User>();

                using (var conn = new SqlConnection(connectionString))
                {
                    conn.Open();

                    const string sql =
                        "SELECT Id, Name FROM Users " +
                        "WHERE CHARINDEX(@term, Name) > 0 ORDER BY Id";

                    using (var cmd = new SqlCommand(sql, conn))
                    {
                        var parameter = cmd.Parameters.Add(
                            "@term", System.Data.SqlDbType.NVarChar, MaximumSearchLength
                        );
                        if (parameter == null) return result;

                        parameter.Value = term;

                        using (var reader = cmd.ExecuteReader())
                        {
                            if (reader == null) return result;

                            while (reader.Read())
                            {
                                users.Add(new User
                                {
                                    Id = reader.GetInt32(0),
                                    Name = reader.GetString(1)
                                });
                            }
                        }
                    }
                }

                // Publish a complete result only after the reader has closed.
                result = users;
            }
            catch (Exception ex)
            {
                // dump all the exception info to the log
                DebugUtils.LogException(ex);

                result = Enumerable.Empty<User>();
            }

            return result;
        }
    }
}
```

Finally, our Dependency Eversion factory:

```csharp
namespace xyLOGIX.App.Models.Factories
{
    public static class GetUserRepository
    {
        [DebuggerStepThrough]
        [return: NotLogged]
        public static IUserRepository SoleInstance()
        {
            IUserRepository result = SqlUserRepository.Instance;
            return result;
        }
    }
}

```

### Testing the handoff

| Search condition | Expected behavior |
| --- | --- |
| Blank search term | Pass an empty sequence to the View without calling the repository factory. |
| Successful query with no matches | Return an empty sequence. Clear old rows. No failure diagnostic is warranted. |
| Successful query with matches | Bind the completed list after the reader closes. |
| Search term over 200 UTF-16 code units | Return an empty sequence without opening a connection. |
| Missing or blank connection string | Return an empty sequence without opening a connection. |
| Query fails before or after reading some rows | Return an empty sequence. Discard partial rows. Record the failure on the ordinary diagnostic path. |
| Repository acquisition throws or returns no service | Pass an empty sequence to the View and clear stale rows. Log a handled exception on the ordinary path. |

In a responsive implementation, keep blocking retrieval off the UI thread. Marshal the completed result back to a live View and discard a superseded search response. Test an older request completing after a newer one.

---

## Loose Coupling and Separation of Concerns: Everywhere, Not Just UI

You’ve seen how we use MVP to separate the User Interface from the Business Logic and the Data Access Layer. But **Separation of Concerns (SoC)** is not just a UI pattern; it is a fundamental engineering philosophy.

If you find yourself writing code that does two different things—like calculating a user's tax *and* logging the result to a file—you have coupled those two things together. This is "spaghetti architecture." If the logging format changes, your tax calculation code shouldn't have to change.

Here are two non-UI examples of how we apply this at xyLOGIX to keep our system loosely coupled.

## Example 1: The Logging Concern

The application can route diagnostics to a file or an external service. The business operation should not have to choose a destination, initialize a logging service or recover from its failure. This example assumes optional diagnostics. A mandatory audit record would require an explicit success contract.

The logging example separates the `ILogger` contract, a common `LoggerBase` and two destination-specific implementations. The abstract base implements the interface and supplies the common behavior that belongs to the family. The concrete strategies can inherit protected dependencies when they need them. The factory maps each supported `LoggingDestination` to its logger.

### 1. The Strategy Definitions

First, we define our strategies and the `enum` that acts as the "selector."

```csharp
public enum LoggingDestination { File, Splunk, Unknown = -1 }
```

Then, we define the C# interface that every single strategy has in common:

```csharp
public interface ILogger
{
    // Mark this logger with the strategy it follows.
    LoggingDestination Destination { get; }

    void LogInfo(string message);
    void LogError(string message);
}
```

The common base rejects blank messages. Concrete strategies own delivery. These transport excerpts omit the actual file and service calls.

```csharp
public abstract class LoggerBase : ILogger
{
    public abstract LoggingDestination Destination { get; }

    public void LogInfo(string message)
    {
        if (string.IsNullOrWhiteSpace(message)) return;

        OnWrite(message, false);
    }

    public void LogError(string message)
    {
        if (string.IsNullOrWhiteSpace(message)) return;

        OnWrite(message, true);
    }

    protected abstract void OnWrite(string message, bool isError);
}
```

The destination-specific code can be tested independently of the selector.

```csharp
public class FileLogger : LoggerBase
{
    public override LoggingDestination Destination { get; } = LoggingDestination.File;

    public static ILogger Instance { [DebuggerStepThrough] get; } = new FileLogger();
    private FileLogger() { }

    protected override void OnWrite(string message, bool isError)
    {
        if (string.IsNullOrWhiteSpace(message)) return;

        /* Append the entry to the file. */
    }
}

public class SplunkLogger : LoggerBase
{
    public override LoggingDestination Destination { get; } = LoggingDestination.Splunk;

    public static ILogger Instance { [DebuggerStepThrough] get; } = new SplunkLogger();
    private SplunkLogger() { }

    protected override void OnWrite(string message, bool isError)
    {
        if (string.IsNullOrWhiteSpace(message)) return;

        /* Submit the entry through the service client. */
    }
}
```

Then, we define factory(ies) for each concrete class:

```csharp
public static class GetFileLogger
{
    [DebuggerStepThrough]
    [return: NotLogged]
    public static ILogger SoleInstance()
    {
        ILogger result = FileLogger.Instance;
        return result;
    }
}

public static class GetSplunkLogger
{
    [DebuggerStepThrough]
    [return: NotLogged]
    public static ILogger SoleInstance()
    {
        ILogger result = SplunkLogger.Instance;
        return result;
    }
}
```

### 2. The Strategy Factory

The factory owns the mapping from destination to service. This example treats an unsupported destination as a configuration error. The selector rejects it at the factory boundary.

```csharp
public static class GetLogger
{
    [DebuggerStepThrough]
    public static ILogger ForDestination(LoggingDestination destination)
    {
        ILogger result = default;

        switch (destination)
        {
            case LoggingDestination.File:
                result = GetFileLogger.SoleInstance();
                break;

            case LoggingDestination.Splunk:
                result = GetSplunkLogger.SoleInstance();
                break;

            default:
                throw new ArgumentOutOfRangeException(nameof(destination));
        }

        return result;
    }
}
```

### 3. Usage

A dedicated writer owns enablement, validated configuration, service acquisition and recovery. Here `Determine.TheLoggingDestinationToUse()` reads the configured policy and returns a supported destination or `Unknown`. The writer handles a missing service or unavailable destination. This design avoids throwing from a static initializer on a business class.

```csharp
internal static class ApplicationDiagnostics
{
    public static void WriteInfo(string message)
    {
        try
        {
            if (string.IsNullOrWhiteSpace(message)) return;
            if (!Properties.Settings.Default.DiagnosticsEnabled) return;

            var destination = Determine.TheLoggingDestinationToUse();
            if (LoggingDestination.Unknown.Equals(destination)) return;

            var logger = GetLogger.ForDestination(destination);
            if (logger == null) return;

            logger.LogInfo(message);
        }
        // Optional diagnostics must never call this writer recursively.
        catch
        {
            // ignored.
        }
    }
}
```

```csharp
public class PayrollProcessor
{
    public void Process()
    {
        ApplicationDiagnostics.WriteInfo("PayrollProcessor.Process: Processing started.");
        /* Perform the business operation even when diagnostics are unavailable. */
    }
}
```

### Extending the logging strategy

A new destination requires its implementation, configuration support and a factory mapping. Existing business calls stay unchanged. Test disabled output, an unknown destination, failed acquisition and a throwing writer. In every case the business operation must still run once.

## Example 2: The Configuration Concern

**The Problem:** Business logic often needs settings (like a timeout limit, a connection string, or a feature flag). Developers usually hardcode `ConfigurationManager.AppSettings["Timeout"]` directly into their classes. This is a nightmare. What if you want to move settings from a `.config` file to an encrypted database or a web-based secret manager? You'd have to find-and-replace that code in a dozen files.

**The xyLOGIX Way:** We encapsulate configuration behind an interface. The business logic asks for what it *needs*, not *where* it comes from.

```csharp
// 1. The Interface
public interface IAppSettings
{
    int ConnectionTimeout { [DebuggerStepThrough] get; }
    bool EnableFeatureX { [DebuggerStepThrough] get; }
}

// 2. The Implementation
public class AppSettings : IAppSettings
{
    [Log(AttributeExclude = true)]
    private AppSettings() { }

    public static IAppSettings Instance { [DebuggerStepThrough] get; } = new AppSettings();

    public int ConnectionTimeout
    {
        [DebuggerStepThrough]
        get
        {
            return ReadSetting(settings => settings.Timeout);
        }
    }

    public bool EnableFeatureX
    {
        [DebuggerStepThrough]
        get
        {
            return ReadSetting(settings => settings.EnableFeatureX);
        }
    }

    private static T ReadSetting<T>([NotLogged] Func<Properties.Settings, T> read)
        where T : struct
    {
        T result = default;

        try
        {
            if (read == null) return result;

            var settings = Properties.Settings.Default;
            if (settings == null) return result;

            result = read(settings);
        }
        catch (Exception ex)
        {
            // dump all the exception info to the log
            DebugUtils.LogException(ex);
        }

        return result;
    }
}

// 3. Factory
public static class GetAppSettings
{
    [DebuggerStepThrough]
    [return: NotLogged]
    public static IAppSettings SoleInstance()
    {
        IAppSettings result = AppSettings.Instance;
        return result;
    }
}
```

Now, your complex service class doesn't know about `Properties.Settings` or `app.config`.

```csharp
public class DatabaseService
{
    private static IAppSettings Config
    {
        [DebuggerStepThrough]
        get;
    } = GetAppSettings.SoleInstance();

    public void Connect()
    {
        if (Config == null) return;
        // The setting can reload. Validate the exact timeout used for this attempt.
        var timeoutSeconds = Config.ConnectionTimeout;
        if (timeoutSeconds <= 0) return;

        /* Connect using timeoutSeconds. */
    }
}
```

### Changing the source of a setting

The configuration service owns the storage format, units and recovery policy. In this example, a failed read yields `0` for the timeout and `false` for the optional feature. The caller rejects a nonpositive timeout before contacting the driver. Use this shared reader only for settings whose type default is a safe fallback. The diagnostic writer must work independently of these settings.

Keep decisions about logging, configuration and presentation behind their respective contracts. An implementation change should reach its consumers through the existing interface. When a contract itself changes, review its callers explicitly.

## Responsibility Across Modules and Classes

### SRP on the `Module` Level

A module groups related projects behind a cohesive purpose. A parser, its contracts and its default-creation policy may belong to the same module while retaining separate owners. Put shared code where every legitimate caller can reach it without introducing a project-reference cycle. Keep the visibility as narrow as that dependency direction permits.

### SRP on the Class Level

A class can expose several methods for one responsibility. Connecting, disconnecting and managing subscriptions can all belong to an event bus. Count the reasons those operations change, then check whether any of them reimplement a rule owned elsewhere.

Take validators, also, for example.  A validator object typically exposes an `IsValid` method.  Such methods generally are intended to write useful messages to the logs as they run rules and validations on the data that they are tasked with accessing.  Sometimes callers may not want extraneous logging, particularly when validation occurs repeatedly or in a hot loop.  For every callable logged validation operation, provide a corresponding `Silent` operation with the same validation contract, signature shape, and failure semantics.  For example, `IsValidThing(...)` should be paired with `IsValidThingSilent(...)`.

Start validation immediately at either entry point. Keep the same acceptance criteria and failure semantics. Give each nontrivial shared predicate one implementation. For validators that implement `IDataValidator`, a substantive logged rejection raises `ValidationFailed` with a corrective reason. The silent path returns the same decision without that notification or diagnostic output. Avoid a ceremonial wrapper or a catch-all method that hides every rule behind a logging flag.

It is also acceptable for validators to have multiple `IsValidXYZ()` operations when they validate distinct, meaningful states of the same target object, such as a workflow context that becomes progressively more populated as a pipeline, chain, or playbook proceeds.  Each callable validation operation follows the same logged/`Silent` pairing rule.

## Composing Algorithms into Workflows

### Choosing a workflow

**One algorithm has one owner. Several algorithms need an explicit order and a rule for finishing.** At xyLOGIX we call that coordination a `Pipeline`, `Playbook`, `Chain` or `FallbackChain`. Begin with the question that decides success.

| Question | Workflow and unit | Continue while | Finish when |
| --- | --- | --- | --- |
| Have we completed the work? | `Pipeline` / `Step` | The next stage has its prerequisites. | All required stages complete, or a failure, blockage or cancellation prevents progress. |
| What does the evidence tell us? | `Playbook` / `Algorithm` | The answer remains open and another rule can contribute. | A conclusion or terminal state is reached, or the rules run out. |
| Did every requirement pass? | `Chain` / `Link` | Every link so far has passed. | The first blocking link fails, or all pass. |
| Which acceptable alternative works first? | `FallbackChain` / `Approach` | The current outcome permits another attempt. | The first acceptable success, a terminal outcome or exhaustion ends the search. |

A Strategy Factory selects **one implementation** for a known mode. A workflow decides **which unit runs next** as results become available. A workflow can obtain its units from factories. A unit can itself coordinate a smaller workflow.

### Chains and fallback chains

In a `Chain` every required link must succeed. Suppose a record needs an account number, a valid check digit and a permitted account status. A missing number ends the chain before a check digit is computed or a status lookup is attempted. If the product must report every validation error at once, define a collection step that deliberately evaluates independent checks and gathers their results.

In a `FallbackChain` each approach offers a way to accomplish the same objective. A cache miss may authorize a lookup in the authoritative store. A cache hit ends the search. An explicit denial or cancellation is terminal when the contract says to stop. List the outcomes that permit another attempt. Define the result returned if every permitted approach misses.

**First means first in the declared order.** A faster low-priority service has no claim on the answer. Where a successful earlier approach must prevent a later call, preserve sequential execution. Discarding a late response cannot undo a prompt, a write, a charge or a disclosure.

### Pipelines

A `Pipeline` advances a piece of work. A wizard gathers information across screens. An import reads, validates, transforms and persists records. Each step checks the facts it needs **when it starts**. A later step may depend on data that an earlier one has yet to produce. Do not demand a completed context at entry to the first step.

State which steps leave effects behind. On failure or cancellation, stop scheduling dependent work. Release resources, roll back uncommitted changes where the transaction permits it and report anything already committed.

### Playbooks

A `Playbook` interprets a context. Each algorithm can contribute evidence, settle the question or report a terminal condition. Record what counts as a conclusive answer, how conflicts are resolved and what an undecided result means after the last algorithm. A rule that finds no evidence may leave a perfectly valid context for the next rule.

For example, one algorithm recognizes an explicit user selection. A second interprets a file header if the selection was absent. A third considers an extension if the header was inconclusive. Inputs may accumulate across rules. When each operation simply tries to obtain the same resource independently, use a `FallbackChain`.

### General Principles

One algorithm needs one focused implementation. Use a workflow when at least two independently meaningful operations share evolving state, a prescribed order and a completion rule. An argument check, assignment or log statement does not require its own class. Unrelated calls and branches in a state machine are insufficient reasons to introduce orchestration.

The orchestrator owns order, prerequisites, context handoff, stopping, cancellation and the final outcome. A unit owns its inputs, operation, output, effects and failure contract. Keep only the facts it needs in its interface. Every unit is a candidate for reuse, a separate component or a nested workflow as the product grows. When another workflow needs that unit, reuse it there.

If the **order itself** is repeated, apply the same ownership test to that sequence. Two workflows can reuse the same units in different orders. Each orchestrator owns its order. Callers invoke the applicable workflow once.

The top-level orchestration class and its corresponding public interface are documentation artifacts as much as they are code.  Their XML documentation should explain what the orchestration component does, identify the ordered units of work, and describe the stopping/success semantics in the same style used by mature xyLOGIX pipeline components.  When the concrete orchestration class has a canonical order, its class-level `<remarks>` should enumerate that order with a numbered XML list.  The interface-level documentation should convey the same operational model without introducing dependency cycles merely for documentation cross-references.

The canonical execution order is always represented by a plain, hard-coded array of the enum that identifies the workflow units.  Use the narrowest conventional declaration for the architecture:

```csharp
private static readonly SomeWorkflowStepType[] StepOrder =
{
    SomeWorkflowStepType.First,
    SomeWorkflowStepType.Second,
    SomeWorkflowStepType.Third
};
```

Use an architecture-appropriate field name such as `StepOrder`, `AlgorithmExecutionOrder`, `LinkOrder`, or `ApproachOrder`.  Do not wrap the canonical array in `IReadOnlyList<T>`, `Array.AsReadOnly(...)`, or another collection abstraction merely to make the array appear more immutable.  The field itself is `private static readonly`; the array is an internal implementation detail whose purpose is to make the prescribed order explicit and easy to audit.

A `readonly` field protects the array reference. Keep the array private, never mutate its elements after initialization and never infer its order from the alphabetic order of the enum declarations.

Document the execution-order field with a `<summary>` explaining that it defines the ordered sequence and a `<remarks>` section that explains why the order is canonical/critical and enumerates the units in the same order as the array.  A later unit may depend on state established by an earlier unit, so reordering must be treated as a behavioral change rather than a formatting preference.

Top-level orchestration methods are diagnostically important.  In non-`Silent` methods, log meaningful precondition gates, the start of each substantial activity, the identity/order of each unit being executed, failure outcomes, early stopping conditions, and successful completion.  Do not add this ceremony to trivial pass-through methods such as `SoleInstance()` accessors, and do not add explanatory gate comments or routine logging to methods whose contract deliberately ends in `Silent`.

### A batch import

Suppose a supplier import must reject an invalid batch before writing any rows and report the first invalid row in file order. A **Pipeline** owns five stages. Each stage has a specific job.

1. **Read.** Load the records into an owned batch. Retain the source ordinal of every row.
2. A **Chain** checks each record's required fields, field formats and permitted ranges. A bad field stops that record's chain. The pipeline admits the batch to resolution only after every required record passes.
3. A **Playbook** interprets the declared supplier format, header and available identifiers until the product-key format is known. An unresolved format blocks the batch. A decision method and Strategy Factory can now choose the key normalizer.
4. A **Fallback Chain** tries the local catalog, then the supplier service on a permitted miss. A hit prevents the remote call. A refusal, cancellation or exhausted search stops this import under its stated contract.
5. **Persist.** After validation and resolution succeed, open the write transaction and persist the rows in file order. A failed write calls for rollback of the open transaction. Report success only after commit succeeds.

Now let rows 2 and 8 both fail validation. Row 8 finishes first. With independent, bounded workers we can still report **row 2** by retaining the input ordinal and waiting for the earlier outcomes that can affect the decision. We make **zero** supplier calls and **zero** writes. If the rows are valid and the local catalog answers every lookup, we still make zero supplier calls.

This gives us an acceptance test for an optimization. The sequential and parallel runs must agree on the selected error, the ordered results and the permitted effects. If even evaluating a later row is forbidden after an earlier failure, keep that portion sequential.

## Depend on the Narrowest Possible Contract

At xyLOGIX, we keep dependencies as narrow as possible.

A method, class, or module should depend only on the facts it truly needs.

If a method only needs an `enum` value and two `int` values, then pass the `enum` value and the two `int` values. Do not pass an entire dialog box, presenter, context object, or service object just because those objects happen to contain the values.

This keeps coupling low.

It also makes the code easier to test, easier to reuse, and easier to move later.

### Bad: Depending on a Whole Object

This is too much coupling:

```csharp
bool CanApplySelectedScope(
    IAssemblyProcessingContext context,
    IExecuteDialogBox dialogBox
);
```

The policy does not really care about the dialog box.

It also may not care about the whole context.

It only cares about the selected scope, the number of assembly files found, and the number of assembly files requested.

By passing the whole dialog box, we make the policy know about UI concerns.

That is a Separation of Concerns violation.

The dialog box is a source of user input. It is not the business rule.

### Good: Depending Only on Required Facts

This is better:

```csharp
bool CanApplySelectedScope(
    AssemblyProcessingScope scope,
    int assemblyCount,
    int assemblyCountToProcess
);
```

Now the policy depends only on the values it must inspect.

It does not know whether the values came from a dialog box, a command-line option, a config file, a test fixture, or another workflow step.

That is the point.

The policy should answer the business question.

The caller should gather the facts.

The applicator should mutate the target object only after the policy approves the choice.

### The Rule

Do not pass a big object when a small value will do.

Do not pass a UI object into business policy code when the policy only needs the values selected by the user.

Do not pass a workflow context into a policy method when the policy only needs a few scalar values from the context.

Ask this question before adding a dependency:

> What is the smallest thing this code must know in order to do its job?

Then depend on that.

### Why This Matters

Narrow dependencies reduce ripple effects.

If a dialog interface changes, a pure policy should not have to change.

If a context object changes, a rule that only needs three values should not have to change.

If we later replace the WinForms dialog with a command-line prompt, JSON config file, or automated test input, the policy should still work.

That is loose coupling.

That is SRP.

That is Dependency Inversion done carefully.

### Example: Clean Responsibility Split

For assembly-processing scope selection, the clean split is:

```plaintext
ExecuteDialogBox
    Collects user choices.

Presenter
    Reads the selected values from the dialog box.

Policy
    Decides whether the selected values are valid.

Applicator
    Applies the approved values to the assembly-processing context.

Pipeline / Orchestrator
    Coordinates the workflow.
```

Each part has one job.

The dialog box does not own business rules.

The policy does not know about UI.

The applicator does not decide whether the selection is valid.

The presenter does not duplicate policy logic.

This keeps the system easier to change without breaking unrelated code.

## Diagnostic Messages Using the `?:` Operator

When the `?:` operator chooses a diagnostic level or message, omit the containing class and method names from the message. Keep the values that explain the decision.

```csharp
DebugUtils.WriteLine(
    result ? DebugLevel.Info : DebugLevel.Warning,
    result
        ? $"*** SUCCESS *** Found {assemblyCount} assemblies. " +
          $"The count is below {maximumUnpromptedAssemblyFileCount}. No prompt is needed."
        : $"*** WARNING *** Found {assemblyCount} assemblies. " +
          $"The count reached or exceeded {maximumUnpromptedAssemblyFileCount}. Prompt the user."
);
```

## Diagnostics and Helper Extraction

Leave a single diagnostic call at the point where the event is understood. A method that merely renames that call adds a step in the debugger without isolating an algorithm. The writer itself has a real responsibility when it controls enablement, formatting, routing or fault containment.

### When to extract a helper

Extract a helper when the behavior has a name and a reason to change. One well-named private helper can serve several sites. A cluster of helpers that share their own dependencies and state is a good candidate for a separate component. Look for the responsibility that holds the cluster together.

## The xyLOGIX C# Implementation Manual

The architectural principles above describe why xyLOGIX software is designed the way it is.  This part of the manifesto defines how those principles are applied in day-to-day implementation.  It consolidates the operational rules that had previously lived mainly in coding-assistant instructions and turns them into a human-readable engineering standard.

These rules are defaults for xyLOGIX software systems.  A repository-specific `CONTRIBUTING.md`, current source pattern, explicit product requirement, or direct maintainer instruction may specialize them.  When two rules conflict, use the most recent and most specific instruction.  Preserve established project behavior unless a requested change requires otherwise.

### Supported Toolchain and Compatibility Baseline

Unless a repository explicitly establishes a different baseline, xyLOGIX desktop software is written for:

- C# 7.3.
- .NET Framework 4.8.
- Windows Forms 2.0 when Windows Forms is involved.
- Windows as the supported operating system when the product is Windows-specific.
- Visual Studio 2022 Enterprise Edition.
- Legacy, non-SDK-style `.csproj` projects.
- `packages.config` where the existing solution uses that package-management model.
- NUnit 4.3.2 for unit tests.
- AlphaFS 2.2.6 for file-system work when AlphaFS is already part of the solution.
- Newtonsoft.Json 13.0.3 for JSON processing when JSON.NET is already part of the solution.
- log4net 3.0.3 for logging.
- PostSharp 2024.1.6 and its compatible pattern libraries when aspects are part of the design.
- Vsxmd 1.4.5 or xyLOGIX DocForge for transforming XML documentation into Markdown, as applicable to the repository.

**The `LINQPad.*` family.** These solutions use C# 7.3 and .NET Framework 4.8 without PostSharp. Keep that boundary intact. Use the repository's diagnostic writer and ordinary C# controls. Attribute-bearing examples elsewhere in this document apply to projects that use those aspects. A static class may omit an otherwise empty static constructor where repository cleanup removes it. Preserve required initialization and its timing.

Do not introduce language features or framework APIs that require a newer C# compiler, .NET Core, modern .NET, or a newer target framework unless the product is deliberately being retargeted.  SDK-style project syntax and modern target frameworks are not interchangeable concepts: SDK-style is a project format, while a target framework is a runtime/API contract.  Nevertheless, the standard xyLOGIX legacy solution should not be converted to SDK style merely for convenience.

Do not regenerate `GlobalAspects.cs` or `AssemblyInfo.cs` unless explicitly requested.  Do not create solution folders or project folders merely to organize source.  The namespace of a source file normally matches the exact name of the project containing it.

Before rolling a custom implementation of behavior that the .NET Framework may already provide, consult the official Microsoft documentation.  Use the framework implementation when it satisfies the required flexibility, fault tolerance, and compatibility.  Prefer a custom abstraction when direct framework coupling would make the system brittle or prevent the design from adapting to changing requirements.

### Source Files, Declaration Order, and Reference Order

Keep one hand-written top-level type per type file. Partial declarations in different files still describe one type. Review all of them, including Designer, presenter and generated parts. Preserve metadata-only files and the structure of generated code.

Present new files in dependency order so each addition can be understood in terms of what came before it. This is a review and handoff convention. C# allows members to refer to others declared later. Place backing fields before their properties and preserve any initialization order on which the program relies.

For a new Strategy Pattern implementation, generate and review the parts in this order:

1. The strategy enum.
2. The strategy interface.
3. The abstract base class that supplies shared Template Method services.
4. The concrete strategy classes.
5. The factory for each concrete singleton or concrete instance creator.
6. The strategy factory that selects the implementation.
7. The client or facade that determines the strategy and invokes it.

Preserve the current file's legitimate header comments exactly when modifying an existing file.  Header comments are the comments that appear before the first `using` directive.  Do not normalize, rewrite, reflow, or replace them unless the repository expressly requires a header change.  When creating a new file, use the repository-specific header from `CONTRIBUTING.md` verbatim.  A required repository header is an exception to the general preference for ASCII-only comments if the required header itself contains a non-ASCII character.

Code excerpts in this manifesto omit repository license headers for readability. When editing actual source files, retain the required header exactly.

Do not add decorative file banners, `File:` banners, `Namespace:` banners, or separator regions that are not already part of the file.  Do not use `#region` or `#endregion`.

Do not use local functions.  When nested `try`/`catch` blocks or a substantial local algorithm suggest extraction, create a private method or, when the containing class is becoming unfocused, move the responsibility to a separate class or singleton service.  Do not extract a helper whose only purpose is to write one log message.

At one recovery boundary, catch the highest applicable type in a shared exception hierarchy that you can handle safely. If the same recovery covers `ObjectDisposedException` and `InvalidOperationException`, catch `InvalidOperationException` once. An unfiltered ancestor catch before its descendant makes the descendant unreachable in C#. A filtered ancestor can fall through. The xyLOGIX rule still favors one recovery path for the same hierarchy. Unrelated exceptions can have separate catches when their recovery contracts differ. Never widen a catch to include failures the operation cannot handle.

#### `AssemblyInfo.cs` presentation

When a legacy project's `AssemblyInfo.cs` file is intentionally created, regenerated, or standardized, use the classic assembly-metadata presentation established by xyLOGIX: the assembly attributes are grouped beneath concise comment blocks for general assembly information, COM visibility, the type-library GUID, and assembly version information.  Long attribute arguments may be wrapped for readability, but formatting does not change the meaning of the metadata.

A style-only `AssemblyInfo.cs` change must preserve the project's existing active attribute inventory, attribute ordering when it is meaningful to the repository, and the values supplied to those attributes.  Do not add, remove, deduplicate, or reinterpret `AssemblyVersion`, `AssemblyFileVersion`, `Guid`, `AssemblyDescription`, or another metadata attribute merely to make different projects look more alike.  A project-specific description remains project-specific.

Use the actual `©` character when copyright text is represented directly in C# source.  Do not emit the literal six-character text `\u00a9` as though it were the copyright symbol.  Preserve the repository's required source encoding so that the character is represented correctly.

### Formatting and Code-Cleanup Boundaries

CodeMaid and JetBrains ReSharper are responsible for final wrapping, indentation, member layout, and cleanup.  Generated or handoff code should be syntactically correct and structurally faithful before cleanup; the cleanup tools may then reflow it according to the maintainer's configured rules.

Formatting differences are not substantive code changes.  Line wrapping, indentation, brace placement, expression wrapping, documentation wrapping, and member wrapping do not, by themselves, represent changes to behavior, architecture, algorithms, public APIs, data flow, validation, exception handling, or dependencies.

Except for preserved source-file headers and XML documentation, ordinary comments should occupy one physical line.  This rule applies to `//` comments and C-style `/* ... */` comments, including explanatory comments.  Newly written non-header comments should use ASCII characters only.

For XML documentation, place each opening and closing non-self-closing tag on its own line, with the documentation text between those tag lines.  Keep self-closing tags, such as `<para />`, `<see ... />`, and `<paramref ... />`, intact.  This is the pre-cleanup source shape; ReSharper may subsequently reflow it.

### Module and Project Taxonomy

A module is a family of related class-library projects.  The root project name identifies the capability, and optional suffix projects separate concerns.  Not every module requires every suffix.

| Project suffix | Responsibility |
| --- | --- |
| No suffix | Concrete classes and abstract base classes. |
| `.Actions` | Static action classes, normally named with short verbs.  Method names complete a readable phrase, such as `Format.FileAsImage(...)`. |
| `.Constants` | Public constants and enum declarations. |
| `.Displayers` | Static display actions for secondary Windows Forms windows and dialog boxes, commonly through a `Display` class. |
| `.Events` | Event-handler delegate declarations and their corresponding `EventArgs`-derived data classes. |
| `.Extensions` | Public static extension classes named `<Type>Extensions`. |
| `.Factories` | Static fluent factories, singleton accessors, and strategy selectors. |
| `.Helpers` | Cohesive helper and utility services shared by the module. |
| `.Interfaces` | Interfaces exposed by the module. |
| `.Tests` | NUnit fixtures and supporting test infrastructure. |

Action and factory classes should read fluently at the call site.  Examples include `Determine.TheModeToUse(...)`, `GetClassInfoValidator.SoleInstance()`, `MakeNewModel.FromScratch()` when the model truly has a parameterless semantic start, `MakeNewWindowWrapper.ForWindowHandle(handle)` when construction requires a handle, and `GetRenderer.ForRenderingMode(mode)`.

Do not create a project simply to hold unrelated leftovers.  Each project and each class must have a cohesive responsibility.  Do not create circular project references.  Remember that an XML documentation `cref` can also create pressure to add a project reference; avoid a cross-reference that would force a circular dependency.  Use `<c>TypeName</c>` for a conceptual mention when a navigable cross-reference would introduce undesirable coupling.

### Magic Values, Constants, Resources, and User-Visible Text

Avoid unexplained literals.  Put reusable constant values in a suitable `.Constants` project or in an existing cohesive constants class.  Name constants according to the nominal category of information they expose.

Use the project's localized resources for user-facing messages, including corrective validation feedback. Follow established Form and Designer conventions for control text. Reuse an existing resource when its meaning matches. Internal diagnostics, identifiers and code-like strings follow the repository's diagnostic conventions.

An enum belongs in the appropriate `.Constants` project.  A file name, attribute name, source-code construct, command-line switch, or other code-like term that cannot sensibly be cross-referenced in XML documentation should be enclosed in `<c>...</c>`.

### Coding to Abstractions and Narrow Contracts

Use the highest-level interface or abstract base class that still exposes the functionality required by the member.  This applies to fields, properties, method parameters, and return types.  Do not expose or depend on a concrete collection type when `IList<T>`, `ICollection<T>`, `IEnumerable<T>`, `IDictionary<TKey, TValue>`, or another narrower abstraction is sufficient.

Implement interface members as ordinary public members of the concrete class. Explicit interface implementation is prohibited throughout xyLOGIX code, including properties, methods, events, and indexers. If an interface collision would otherwise force explicit implementation, change the abstraction boundary instead of qualifying a member with the interface name.

Do not pass a large context, form, model, or workflow object to a policy that only needs a few values.  Gather the required facts at the orchestration boundary and pass the narrowest possible contract.  This reduces ripple effects, improves testability, and keeps business rules independent from UI and infrastructure.

Avoid constructor injection as a universal default.  xyLOGIX usually expresses Dependency Inversion through singleton services:

- A concrete singleton exposes a public static `Instance` property typed as its interface.
- A separate static factory exposes `GetXxx.SoleInstance()`.
- A client stores the dependency in a private static property typed as the interface.
- The property accessor is decorated with `[DebuggerStepThrough]`.

Constructor arguments are appropriate when an object's identity or immutable state genuinely depends on the supplied values, as with many `EventArgs` classes.  They should not be used merely to push a large dependency graph through every constructor in a system.

#### Validator-interface dependency closure

Apply the following reference rules to modules using the shared xyLOGIX validator architecture. An established standalone validator such as `LINQPad.CommandLine.IFileWildcardValidator` keeps its existing contract. A naming resemblance alone does not introduce a project dependency.

Validator interfaces in that architecture follow the shared validator contract and derive, directly or through the validator hierarchy, from `IDataValidator`, which is declared in the `xyLOGIX.Validators.Data.Interfaces` project.

Whenever a class-library project consumes an `IXXXValidator` abstraction as a reusable/singleton dependency property, that project must also carry a project reference to `xyLOGIX.Validators.Data.Interfaces`.  Do not assume that a reference to the more-specific validator-interface assembly is sufficient merely because the C# source names only `IXXXValidator`; the inherited `IDataValidator` contract is part of the dependency closure.

When adding such a dependency, add the required project reference positively.  Do not use this rule as an excuse to remove or police unrelated references.

### Method Design: Result Variables, Fault Tolerance, and Early Gates

Declare `result` near the beginning of every ordinary non-void method. Give it the documented safe answer before any gate can return it. When every path assigns the answer before reading it, an explicitly typed local without an initializer avoids an assignment that would never be observed. Iterators, accessors and [trivial parameterless construction](#trivial-fromscratch-construction-boundary) have distinct contracts. Typical defaults for an ordinary method include the following.

- `false` for a Boolean operation.
- `string.Empty` for a text-producing operation.
- For a single reference, consider `null` only when absence is meaningful, documented and handled by callers. Prefer an available, safe domain default.
- For a list or other collection, prefer an [empty, non-null result](#empty-collection-results) of the promised type.
- The enum's `Unknown` member for a selector or determination method.
- The original input when the operation explicitly promises to preserve it on failure. Idempotence alone gives no such guarantee.

Once `result` exists, it owns the method's answer. Every ordinary `return` statement in that method returns `result`. Do not bypass it with a primitive literal, enum member, constructor/factory call, subordinate method call, or another direct expression. This keeps eager exits, the normal completion path, and exception handling on one visible return contract.  This rule does not force a `result` variable into a member that is intentionally covered by one of the manifesto's narrow expression-bodied exceptions.

Iterator blocks use `yield return` and `yield break`. A `void` method, constructor, abstract declaration, interface signature, external declaration or property accessor needs no artificial result variable. The [trivial construction exception](#trivial-fromscratch-construction-boundary) is deliberately narrow.

For `async Task`, finish normally or use a bare `return;`. For `async Task<T>`, control the value of type `T` through `result` and return it. A synchronous method that returns a task supplies a valid task even on a no-work path. When the payload is a collection, an empty payload is distinct from a missing task.

Catch a plausible failure at a boundary that can honor its recovery contract. Restore the safe result, issue the appropriate diagnostics and stop the failed operation. Do not let a catch-all turn requested cancellation into success, an empty result or an ordinary lookup miss. Where cancellation is part of the contract, propagate it or convey it through the designated cancellation outcome.

#### Empty collection results

**Prefer an empty collection over `null`.** At xyLOGIX, a search that finds no matches and a search that handles a failure normally return the same empty result. Calling code can enumerate either one. The returned collection answers “Which items are available?” It cannot establish that the operation succeeded.

| Promised result | Empty value | Caller expectation |
| --- | --- | --- |
| `IEnumerable<T>` | `Enumerable.Empty<T>()` | Safe to enumerate, with no elements. |
| `T[]` | `Array.Empty<T>()` | Length zero. No valid index. |
| `List<T>` or a writable `IList<T>` | `new List<T>()` | Fresh mutable storage for this caller. |
| Writable `IDictionary<TKey, TValue>` | A fresh empty dictionary with the promised comparer | Independent mutations and the same key semantics as a populated result. |
| Iterator | `yield break;` before the first item | No items produced. Earlier yields cannot be withdrawn. |

A non-null empty result does not make index zero valid. Do not share writable empty instances across calls. If a failure must produce no rows, collect rows privately and publish only after successful completion. Once an iterator has yielded a row it cannot fulfill that guarantee after a later failure.

Use `null` cautiously for any return type. If zero is a valid answer and failure must be distinguished, consider a `Try` method with a status and an output. Preserve a distinct, explicitly documented null sentinel when compatibility requires it. Do not silently change an established public contract. Where an operation must prove completion before writing, replacing or deleting data, check a separate status or a dedicated operation's outcome. An empty query result alone cannot authorize a destructive follow-up.

Document the empty outcomes, partial-result policy and diagnostics in both interface and implementation XML. Test the zero-match path and a failure after a partial read. For the [user search example](#testing-the-handoff), both produce zero rows. Only the handled failure generates an exception diagnostic on the ordinary path.

#### Harmless no-op policy boundaries

Do not throw an exception merely to enforce an intentional defaults-only/read-only policy when ignoring the attempted operation is harmless and is itself the documented contract. In particular, a defaults-only/read-only implementation that must satisfy an existing get/set interface property may implement the setter as an ordinary public no-op. Document that assignments are silently discarded and that the getter continues to expose the canonical default/read-only value.

Do not use `NotImplementedException` or `NotSupportedException` as a substitute for this intentional no-op behavior. Those exception types communicate that an operation is unavailable or unsupported; they are not the preferred xyLOGIX mechanism for a benign setter whose deliberate contract is to ignore assignment. Conversely, do not silently discard an operation when the caller must be told that requested state could not be changed. In that case, redesign the contract or use the method/property shape that communicates failure explicitly.

For example, a defaults-only object can keep returning the same directory after a caller attempts an assignment if the contract explicitly permits that behavior. A settings editor that promises to save a new directory must report a failed write. Use a read-only contract or an operation with an observable outcome when that distinction matters.

#### Trivial `FromScratch()` construction boundary

When all of the following are true, prefer an expression-bodied `FromScratch()` member:

- the method accepts no input parameters;
- its only substantive action is `new FrameworkType()` or `new StraightforwardBuilder()` for a builder whose purpose is to construct/configure a framework object;
- no validation, I/O, native call, callback, reflection, external state, or other enabler is involved; and
- construction is not documented to use `null` as an ordinary failure result.

In this specific situation, do not introduce `try`/`catch`, do not create a `result` variable, and do not apply `?.` to the newly created object.  The concise expression body is more accurate because there is no alternate control-flow contract to model.  This exception is intentionally narrow and does not weaken the normal fault-tolerance requirements at real failure boundaries.

#### Validate at every method boundary

Each method is responsible for the assumptions it makes. This includes a private method called from one place, a strategy obtained from a trusted factory, an event handler and a cleanup helper.

1. Check each reference argument for null before using its members, indexing it or invoking it. For an unusable reference use `if (thing == null) return;` in a void method or `if (thing == null) return result;` in an ordinary result-bearing method. Use a documented alternative when null has a defined meaning.
2. Check the state the operation actually requires. A non-null object may be disposed, disconnected, uninitialized, empty, read-only or owned by another thread. A non-null string can still be blank. A non-null collection can contain null elements.
3. Validate non-nullable values against their domains. Check ranges, lengths, indexes, defined enum members and finite numeric values where required. A nullable value may also be absent. A Boolean needs a meaningful interpretation in the current context.
4. Treat every returned reference, status and output as a new boundary. Split a composed call when its intermediate result may be unusable. Give that result a descriptive name and validate it before the next operation.
5. Validate the state required for this step. If another thread can change that state between checking and acting, use the owner's synchronization or a coherent snapshot. Handle failure at the point of use even after a successful check.

Use separate eager-return gates for independent failures. In a logged method identify the condition that failed. In a silent method keep the same decisions quiet. A combined predicate such as `string.IsNullOrWhiteSpace(value)` can own a single domain question.

**Conditional access and coalescing.** Use `?.` or `?[]` when absence is an allowed outcome. Use `??` when a null result has a specified fallback. In `candidate?.Name ?? defaultName`, an absent candidate and a missing name both select the fallback. Check that both cases mean the same thing. Keep an explicit gate if absence must stop work, preserve a result, trigger a diagnostic or distinguish failures.

After a guard proves the same reference non-null, use ordinary member access. Review ReSharper's suggestion against the actual lifetime, including any intervening assignment or second property read. A null check on one reading of a mutable property proves nothing about the next reading. Never remove a required guard because today's callers check first. C# 7.3 does not support `??=`.

Prefer negated, fail-fast gates:

```csharp
if (!condition)
    return result;

ContinueTheOperation();
```

This is preferred to deeply nesting the successful path inside an `if` block. Keep cyclomatic complexity low and terminate invalid paths as early as possible.

When a gate's satisfied branch must return a value different from the state that should apply after the gate, establish the provisional answer **before** evaluating the gate. Return `result` inside the satisfied branch, and restore `result` immediately after the branch when execution continues and that provisional value is no longer the correct answer.

For example:

```csharp
result = true;

if (condition)
{
    return result;
}

result = false;
```

Do not instead write:

```csharp
if (condition)
{
    result = true;
    return result;
}
```

when `true` is merely the gate's provisional answer and the same state can be established before the gate. Likewise, do not write `return true;` or `return false;`. The purpose of the pattern is to make `result` visibly control the method's answer, not to add a ceremonial assignment immediately before a return.

A simple method with no meaningful gate may calculate or assign its final answer into `result` and then return `result` once. The prohibition against immediate gate-local assignment is not a prohibition against a short method; it is a prohibition against bypassing deliberate result-state control.

Bounds-check indexes, lengths, dimensions, counts, enum values, numeric ranges and file paths before use, even when an earlier caller was expected to validate them. These checks can catch malformed inputs and stale assumptions. They do not guarantee protection against memory corruption or a single-event upset.

When an operation requires an existing file or directory, check the path kind and any absolute-path requirement. Use AlphaFS where it is already the solution's file-system abstraction. Handle failure at the operation itself even after an existence check succeeds.

#### Collection gates, validator delegation, and `foreach` control flow

When a method is designed to iterate, search, filter, or otherwise inspect a collection, validate the collection reference before beginning the operation.  If an empty collection cannot possibly produce a useful result for that method's contract, gate it explicitly before entering the loop or search.  Do not rely on the fact that `foreach` simply executes zero iterations for an empty collection; make the semantic no-work condition visible in the code.

When the collection exposes an integer `Length` or `Count`, use `<= 0` for the empty/useless gate rather than `== 0`.  This is the standard xyLOGIX defensive shape for integer cardinality values.  For an arbitrary `IEnumerable<T>`, do not enumerate it merely to obtain a count unless a stable snapshot, repeated access, or another real requirement already justifies materialization.

Use the `params` keyword for an array parameter when the operation is naturally variadic and callers should be able to supply zero, one, or many values through the normal C# calling syntax.  Whether a zero-element array is semantically accepted is still determined by the method's contract; `params` affects the call shape, not validation policy.

Protect a method's own use of an argument. If its first operation delegates the domain check to `IFileWildcardValidator.IsValidSilent(...)`, let the validator reject an invalid pattern. Do not reproduce its wildcard grammar at the call site. If the caller must inspect the string before invoking the validator, guard that access. The validator must remain safe when called directly.

This example requires a nonempty, stable array. The validator owns the element rules and accepts a null element as an input to reject. The operation honors the caller's cancellation token.

```csharp
var result = false;

cancellationToken.ThrowIfCancellationRequested();
if (items == null) return result;
if (items.Length <= 0) return result;
if (Validator == null) return result;

result = true;

foreach (var item in items)
{
    cancellationToken.ThrowIfCancellationRequested();
    if (Validator.IsValidSilent(item)) continue;

    result = false;
    break;
}

return result;
```

Use `continue` for an accepted item and reset `result` before breaking on rejection. Avoid returning from the loop body. If the contract accepts an empty input, give that case its documented answer. Never leave a provisional success in place after an interrupted validation.

#### Boolean-result pattern

For a Boolean method, `result` is the single source of truth for the method's answer. Initialize it to the documented safe/default value unless the next gate deliberately requires a provisional success value. Never use `return true;` or `return false;`; every ordinary return is `return result;`.

Confirm all required statuses and postconditions before setting success. The standard completion comment below applies only after those checks have passed and any remaining failure would have raised an exception.

```csharp
/* If we made it this far with no Exception(s) getting caught, then assume that the operation(s) succeeded. */
result = true;
```

When a gate itself represents a successful early-exit condition, use the controlled-state form:

```csharp
result = true;

if (successCondition)
{
    return result;
}

result = false;
```

The restoration after the gate is mandatory when execution continues and success has not yet been established. If `result` legitimately needs to remain `true` for the subsequent path, do not reset it merely for ceremony.

The inverse pattern is equally valid when a gate's provisional answer is failure but the surrounding method is currently in a success state:

```csharp
result = false;

if (failureCondition)
{
    return result;
}

result = true;
```

Choose the initial/provisional state that communicates the actual contract. The important invariants are that the gate returns `result`, the state is established before the gate whenever practical, and fall-through code restores or advances `result` deliberately rather than relying on primitive return literals.

#### Incrementing and decrementing

Use `++` or `--` for a unit step in the iterator expression of a `for` loop. Elsewhere use `Interlocked.Increment(ref value)` or `Interlocked.Decrement(ref value)` for supported counters that can be passed by reference, including local counters. An ordinary property cannot be passed by `ref`. An atomic increment protects only that update. Synchronize any larger operation that must remain consistent.

#### Helper extraction

Extract a helper when the logic is meaningful, reusable, independently nameable, or large enough to obscure the caller.  Do not extract a one-line logging wrapper.  A class with a few public methods and a very large number of private helpers is a signal that responsibilities should be split into separate services, actions, strategies, pipeline steps, or policy objects.

#### Cleanup in finally

A `finally` block tells us **which actions to attempt and in what order**. Give each distinct action a reusable, accurately named method. Call it directly. Put null checks, state checks, any early return and the action's recovery policy inside the method. C# prohibits control from leaving a `finally` block by `return`. A method called from that block can return to its caller normally, allowing the next cleanup action to run. Continue to use `using` for ordinary, scoped `IDisposable` ownership.

In `FileOpenDialogFactory`, ownership of an activated dialog can pass to the caller. Clear the local reference once transfer succeeds. The remaining reference, if any, represents the factory's responsibility. This excerpt shows the end of the acquisition method.

```csharp
finally
{
    /* Only a wrapper that was not transferred to the caller remains here. */
    TryReleaseActivatedDialog(comObjectLifecycleManager, activatedDialog);
}
```

The same helper serves every equivalent release site in that scope. Its XML documentation should state what the manager releases, who owns the wrapper, and how the helper behaves if either reference is absent or release fails.

```csharp
private void TryReleaseActivatedDialog(
    IComObjectLifecycleManager comObjectLifecycleManager,
    object activatedDialog
)
{
    try
    {
        if (activatedDialog == null) return;
        if (comObjectLifecycleManager == null) return;

        comObjectLifecycleManager.Release(activatedDialog);
    }
    catch (Exception ex)
    {
        // dump all the exception info to the system console
        LibraryDiagnostics.WriteExceptionDetails(ex);
    }
}
```

The factory knows whether it still owns the wrapper. The lifecycle manager owns the rules for releasing it. Respect the applicable COM apartment and lifetime. A non-null reference alone never grants permission to release somebody else's resource.

For a second action, such as detaching an event handler, call a second focused method in the required order. A failed best-effort release must leave the original outcome intact and allow independent cleanup to proceed. Its diagnostics must also be safe. A silent path uses the corresponding silent release and suppresses exception output. For mandatory actions such as commit, surface failure through the operation's contract. Do not turn a failed transaction into success by hiding it in a best-effort helper.

Ensure that the manager is available before taking responsibility for a resource. Test missing input, missing service, transfer and throwing-service paths. The helper makes no call when either reference is missing. Transfer clears the local. A retained wrapper with a usable manager receives one release attempt, even if that attempt fails. Never release the same resource twice.

### Logged Methods and Silent Methods

A normal logged method uses verbose, explicit gates.  Before each gate, write an informational message stating what is being checked.  On failure, write an error or warning message, log the result when the repository pattern requires it, and return the default result.  On success, write a success message and proceed.  Leave a blank source line after each `DebugUtils.WriteLine(...)` call in pre-cleanup generated code.

PostSharp method-entry and method-exit records are not a substitute for method-body diagnostics.  If a method remains normally logged because its invocation is diagnostically valuable, then its meaningful input/dependency gates, major activities, failure paths, and successful completion should be visible through the established `DebugUtils.WriteLine(...)` patterns and explanatory gate comments.  A method that is too hot, too trivial, or too low-level for useful internal log-file diagnostics should normally suppress PostSharp entry/exit logging instead of contributing empty call/return noise.

A method intentionally named with a `Silent` suffix is different.  It should perform the same validation gates without the verbose diagnostic commentary and routine `DebugUtils.WriteLine(...)` calls.  Do not make a silent method noisy in the name of consistency.  Do not add explanatory gate comments to `Silent` code merely to parallel the logged implementation; the silent path should remain intentionally terse and mechanically focused on the validation itself.

Silence is transitive.  A `Silent` method must not call a dependency whose ordinary implementation writes diagnostic output merely because the `Silent` method itself contains no logging statements.  If a silent validation path must invoke another operation that is ordinarily logged, then use or provide an appropriate silent counterpart for that dependency.  Exception handling on a silent path likewise must not send exception information to the log merely because the corresponding logged path does so.

For validators, do not implement a logged entry point as a one-line call to its `Silent` twin, and do not implement the `Silent` entry point as a one-line call to the logged method.  Both entry points should begin evaluating the validation contract immediately.  This keeps the logged path diagnostically explicit and keeps the silent path genuinely independent from logging behavior.

Likewise, do not expand trivial pass-through methods such as `GetXxx.SoleInstance()` with gate/activity/failure logging when the method only returns an already-established singleton reference.  Diagnostic logging belongs where a reader of the log gains meaningful information about validation, orchestration, state transition, native/enabler work, or a failure mode.

When a validator is called repeatedly inside a hot loop, search, enumeration, or candidate scan, prefer its `Silent` operation when an enclosing algorithm or orchestrator already logs the meaningful high-level activity and outcome.  Logging every rejected candidate can obscure the useful diagnostic narrative and impose unnecessary overhead.  Use the logged operation when the individual validation decision itself is diagnostically significant.

Do not create a helper whose entire responsibility is to write a single logging statement.  Logging supports a user-benefiting responsibility; it is not, by itself, a responsibility that justifies another method or class.

#### Diagnostics belong to the writer

In `LINQPad.CommandLine` the caller describes the event. `LibraryDiagnostics.WriteFormattedLine` decides whether diagnostics are enabled. Put the switch in the writer and call it directly.

```csharp
LibraryDiagnostics.WriteFormattedLine(
    $"FileOpenDialogFactory.Create: Result = '{result}'"
);
```

The writer checks `Enabled` internally before rendering the message with `CultureInfo.CurrentCulture`. Library diagnostics are disabled by default. Remove repeated `if (LibraryDiagnostics.Enabled)` blocks around individual writes. A caller with an independent business condition still owns that condition.

C# evaluates argument expressions before entering the writer. Keep expressions safe and free of required side effects. Never perform a release, advance an iterator or fetch remote data merely to construct a diagnostic. A disabled writer does not make an unsafe expression safe.

A `Silent` method stays quiet even when the switch is on. Test first use, factory acquisition, validation, exception handling and cleanup in that mode. Never toggle the global switch to silence one operation while others are running.

### PostSharp, Logging, and Diagnostic Conventions

Apply the following PostSharp rules where the project uses PostSharp. Preserve the [repository-specific implementation profile](#the-xylogix-c-implementation-manual).

- Apply `[Log(AttributeExclude = true)]` to every declared constructor of a concrete class, including static constructors. Preserve the project convention for constructors on abstract classes.
- When the project requires explicit suppression of static-constructor tracing, use its `staticctorpssl` Live Template. A static class may omit an empty static constructor where that is the established cleanup convention. Never remove substantive initialization or change an initialization guarantee for cosmetic reasons.
- Apply `[Log(AttributeExclude = true)]` to concrete `*Core` and `*Silent` implementations, including overrides. Keep this attribute off abstract methods and interface method declarations. A logged wrapper owns routine diagnostics. A silent path stays quiet through every dependency.
- Keep routine log-file diagnostics out of `*Core` methods. For other methods that already write useful `DebugUtils.WriteLine(...)` diagnostics, normally retain automatic tracing.
- Never apply `[Log(AttributeExclude = true)]` to an enum.
- Global aspects already suppress logging of property getters and setters and event adders and removers; do not add `[return: NotLogged]` to properties merely because their type is complex.
- Apply `[NotLogged]` to method parameters that contain strings, objects, structs, collection references, XML nodes, framework objects, and other complex or non-scalar data.
- In PostSharp-instrumented code, apply `[NotLogged]` to `out` and `ref` parameters even when the element type is scalar.
- Treat `object` as complex.
- Apply `[return: NotLogged]` to methods that return a string, object, interface, collection, struct, or other non-primitive/complex value.

Use `DebugUtils.WriteLine(...)` for ordinary informational, success, warning, error, and debug messages.  Except for established exceptions, the message begins with the literal containing type and method name, such as `ClassInfoValidator.IsValid:`.  Do not use `GetType().Name` to construct the prefix.

When `?:` selects the level, the message or both, omit the containing type and method prefix from the message, as in the conditional diagnostic example.

Immediately before every `DebugUtils.LogException(ex);` call, place this exact ordinary comment:

```csharp
// dump all the exception info to the log
```

When XML documentation cross-references this method, use the full signature `M:xyLOGIX.Core.Debug.DebugUtils.LogException(System.Exception,System.Boolean)`.

### XML Documentation Standard

Every code entity must be documented, regardless of accessibility.  This includes public, protected, internal, and private classes, structs, interfaces, enums, enum members, delegates, events, fields, constants, properties, methods, constructors, and parameters.

XML documentation is part of the product.  It is transformed into Markdown and must read like professional Microsoft Learn-style documentation.

#### Developer-facing contract documentation

Write XML documentation for the developer who must consume, debug, extend, or maintain the code later.  The primary questions are not "what statements does this method execute?" but rather "what is this abstraction?", "why does it exist?", "when should I use it?", "what can I rely upon?", and "what can go wrong?"

A useful summary identifies the semantic responsibility of the type or member.  Useful remarks explain matters that affect correct use or maintenance, such as:

- The scenario for which the member is intended.
- Preconditions and meaningful postconditions.
- The distinction between this member and a related or competing entry point, including when a caller should choose one instead of the other.
- Safe/default behavior for invalid input or caught failures.
- Exceptions that intentionally escape the API boundary.
- Observable side effects or state transitions.
- Resource ownership, disposal, native-handle lifetime, time-of-check/time-of-use, or external-state assumptions.
- Concurrency, reentrancy, thread-affinity, synchronization, or snapshot semantics when they affect safe use.
- Performance or repeated-call considerations when they materially affect the caller's choice.

Do not paraphrase the implementation line by line.  Avoid documentation whose main content is that the method "calls X, then checks Y, then assigns Z" unless one of those implementation details is itself part of the public or maintenance contract.  Source code already tells a maintainer how the implementation is currently written; XML documentation should explain the intent and constraints that must survive a future refactor.

When several public members represent alternative policies or operating modes, document the conceptual difference at the type level when practical and reinforce the caller-selection guidance on the individual members.  A developer should not need to read the implementation to discover which public entry point is appropriate.

Apply this standard on every documentation pass, including documentation written for private/internal members.  Private-member documentation should help a future maintainer preserve invariants and understand why the member exists without exposing irrelevant implementation trivia in public contracts.

#### Fluent-builder documentation

Treat a fluent builder as a public state machine for object construction.  Document the builder interface, concrete builder class, every builder state property, every fluent stage method, every factory entry point, and every terminal method.  The documentation should tell a maintainer what construction fact has already been captured, what fact the current method accepts, and whether the returned value is another builder stage or the completed object.

For an intermediate stage, the `<returns>` documentation identifies the next interface/stage and explains what must still be supplied when that distinction is useful.  For a terminal stage, the `<returns>` documentation identifies the actual completed product type.  Do not document a deterministic expression-bodied `FromScratch()` as though `null` were a normal failure result when the implementation simply invokes a parameterless constructor.

Keep interface-member and implementation-member documentation semantically aligned.  The documentation describes the contract and the semantic role of each stage, not the private field assignments used to remember constructor arguments.

#### Tag order

For a method, use applicable tags in this order:

1. `<summary>`
2. `<typeparam>` for each type parameter in declaration order
3. `<param>` for each parameter in declaration order
4. `<remarks>`
5. `<returns>` for a returned value, or `<value>` for a property when applicable
6. `<exception>` for exceptions that can reach the caller

Do not add tags that do not apply.  Do not use `<example>` sections.  Put illustrative material in `<remarks>` and separate distinct paragraphs with self-closing `<para />` tags.  Do not place `<para />` at the beginning or end of a `<remarks>` section.

#### Cross-references

Use fully qualified `cref` values when doing so is semantically correct and does not create undesirable project coupling:

- `T:` for classes, interfaces, structs, delegates, and enums.
- `F:` for fields, constants, enum members, `System.String.Empty`, and `System.Guid.Empty`.
- `P:` for properties.
- `M:` for methods.
- `E:` for events.

Use `<paramref name="..." />` only when referring specifically to the method parameter.  A coincidentally identical word in ordinary prose does not need `<paramref>`.

Use `<c>...</c>` for file names, source constructs, attribute names, comments, command-line switches, literal examples, and conceptual type mentions that should not or cannot become navigable cross-references.  Enum projects are commonly dependency leaves, so an enum's documentation should often use `<c>InterfaceName</c>` for the strategy interface rather than creating a reverse project reference solely for a `cref`.

#### Language keywords and type names

Use `<see langword="null" />`, `<see langword="true" />`, and `<see langword="false" />` when referring to those C# language keywords.  Do not use `<c>null</c>`, `<c>true</c>`, or `<c>false</c>`.  Use `<see langword="..." />` only when the prose actually refers to the language keyword.

Do not write the bare word `string` when the documentation refers to the .NET type.  Use `<see cref="T:System.String" />`.  Apply the same fully qualified approach to other framework types.

#### Parameter documentation

Every `<param>` body begins with `(Required.)` or `(Optional.)`.

Describe a reference-type parameter as a reference to an instance of the relevant type.  Describe value types and primitive values as values, not references.  In xyLOGIX documentation, `System.String` is described as `A <see cref="T:System.String" /> ...`, not as a reference.  Use language that accurately distinguishes an object reference from a scalar or value.

When a sentence begins with a conditional, use the form `If ..., then ...`.

#### Remarks and failure behavior

Method remarks should explain information that a caller needs to know, including alternate paths and behavior for invalid inputs.  State what happens when a reference is `null`, when text is blank or `System.String.Empty`, when a count or index is out of range, when a collection is empty, or when an exception is caught.

Describe what the caller actually receives. For the repository search above, a suitable return contract is the following.

```xml
<returns>
  A non-null sequence of matching users ordered by user ID.
  Invalid input, missing connection settings, no matches and handled
  failures all produce an empty sequence. If retrieval fails, the
  repository discards any rows already read.
</returns>
```

State diagnostic behavior separately in `<remarks>`. An ordinary path may report a handled exception through an opt-in writer. A silent path produces no such output. Document only exceptions that can reach the caller in `<exception>` tags. A Boolean method can document its failure value with `<see langword="false" />`.

#### Field documentation

Document every field.  When a field backs or caches a property, the field summary should explain the property's purpose and the field's role.  Its remarks should include a note in this form:

```xml
<b>NOTE:</b> The purpose of this field is to cache the value of the <see cref="P:Fully.Qualified.Type.Property" /> property.
```

#### Interface documentation

An interface summary begins with:

> Defines the publicly-exposed events, methods and properties of ...

Keep interface member documentation and implementation member documentation as close as possible.  Do not mention a private helper in documentation that must also describe the corresponding interface member.

#### Pluralization and US English

Use American English.  When prose genuinely needs to allow singular and plural, use the xyLOGIX parenthetical plural style, such as `parameter(s)`, `box(es)`, and `discovery(ies)`.  Do not insert parenthetical plurals where grammar or meaning does not require them.

### Fields, Properties, and Accessors

Prefer auto-properties.  Introduce a backing field only when:

- Updating the property must raise an event.
- A read-only property caches an expensive or stable value.
- The current design requires additional state that cannot be expressed cleanly by an auto-property.

Place a backing field before the property it supports.  Prefix private fields with an underscore when that is the repository convention.  Windows Forms control fields are the deliberate exception: control fields never use a leading underscore and instead use lower camel case with a meaningful control-type suffix.

Decorate every getter and setter at accessor level with `[DebuggerStepThrough]`.  Add `using System.Diagnostics;` when required.  Do not add `[return: NotLogged]` to property getters; PostSharp global aspects already suppress accessor logging.

When a class implements an interface property, implement it as an ordinary public property; never use interface-qualified explicit implementation syntax. For a defaults-only/read-only implementation that must satisfy a get/set interface property, a documented public no-op setter is permitted. The getter exposes the canonical default/read-only value, the setter silently discards assignments, and both accessors continue to follow the normal `[DebuggerStepThrough]` convention.

Do not alias a simple property value into a local variable merely for convenience.  Access the property directly so that the code clearly expresses the source of the value.  A local snapshot is appropriate when the property is volatile, computationally expensive, stateful, intentionally read once, or must remain stable throughout an operation.

### Events and Event Invocation

Do not declare an event that is never raised.  Every event must represent an actual observable state transition or action in the implementation.

Each event has a corresponding protected virtual invocator named `On<EventName>`.  The invocator invokes the event through the null-conditional operator.  Call the invocator rather than invoking the event directly elsewhere.

```csharp
protected virtual void OnChanged(EventArgs e)
    => Changed?.Invoke(this, e);
```

An event invocator is one of the narrow cases where a concise expression body may be retained when it matches current project style.  A class that exposes a protected virtual invocator cannot remain `sealed`.

Every `IXXXValidator` in the shared xyLOGIX validator family derives from `IDataValidator`.  Logged validation entry points raise the inherited `ValidationFailed` event when substantive validation fails and supply a `ValidationFailedEventArgs` message that tells the caller what must be corrected.  The message identifies the invalid setting and states its permitted range, set, or format whenever one exists.  Silent validation entry points remain silent and do not raise user-facing validation notifications.

A UI presenter that initiates synchronous validation subscribes to `ValidationFailed` immediately before the logged call. Its `finally` block calls a focused detachment method immediately afterward. Detach from the same validator instance on the proper thread. A stale subscription can retain a short-lived View or Presenter and send later validation events to the wrong window.

For a property-sheet Apply operation, `DoApplyChanges` is an accepted special-case name when the method communicates an action rather than a conventional event notification.

Event delegates and `EventArgs`-derived classes belong in the module's `.Events` project.  Event-handler delegate names normally end with `EventHandler`.

### Enum and Validator Conventions

Put enum declarations in `.Constants` projects.  Document the enum and every member.

Unless protocol compatibility or persisted numeric values require otherwise:

- Arrange ordinary members alphabetically.
- Do not assign explicit numeric values to ordinary members.
- Place `Unknown` last.
- Assign `Unknown = -1` explicitly.

Do not decorate an enum with PostSharp logging attributes.

The underlying default value of an enum is zero. With `Unknown = -1`, `default(BalloonColor)` is `Blue` in the example above. Initialize an undecided selector explicitly to `BalloonColor.Unknown`. Preserve the numeric identities of published, persisted, serialized and interop enums. Do not reorder existing members when that would change their meaning.

Validate enum inputs through the module's validator service rather than relying only on a cast or assuming that the value is defined.  A value can be outside the declared set.  A validator should normally reject `Unknown` for operations that require a concrete strategy.

A validator's callable validation surface should be symmetrical: every logged validation operation has a corresponding `Silent` operation that validates the same contract.  This applies not only to a generic `IsValid(...)` entry point, but also to meaningful specialized operations such as `IsValidConfiguration(...)`, `IsValidCandidate(...)`, or `IsValidForExecution(...)`.

A logged validator and its `Silent` counterpart accept the same inputs, reject the same invalid states and agree on the returned decision and recovery contract. The ordinary operation issues applicable diagnostics and validation notifications. The silent operation suppresses both. This rule concerns validation outcomes. [Paired singleton accessors](#paired-singleton-accessors) can deliberately let the caller handle an acquisition exception on the silent path.

Do not make one validation entry point a ceremonial alias for another.  A public or otherwise callable validator method should begin carrying out its advertised validation immediately when invoked.  In particular, avoid implementations such as `IsValid(...) => IsValidSilent(...)`, `IsValidSilent(...) => IsValid(...)`, or an entry point whose only substantive statement is a call to a single broad helper that performs the entire validation.  Narrow helpers remain appropriate for cohesive sub-rules or reusable predicates, but the entry point itself must remain a real validation boundary.

When silent validation depends on another component, preserve silence across that dependency graph.  A silent validator must not indirectly emit diagnostics by calling a logged snapshot provider, parser, resolver, or subordinate validator.  Provide and use a silent counterpart when the dependency participates in the validation path and its ordinary form is noisy.

### Collections, Enumeration, LINQ, and Concurrency

Do not enumerate an `IEnumerable<T>` repeatedly without understanding its source.  Multiple enumeration can repeat expensive work, advance a state machine, or observe different state.  Materialize when a stable snapshot or repeated access is required.

When a stable view is required, take a snapshot while the owner guarantees safe enumeration. For a shared mutable collection, coordinate with every writer while copying, then release the lock before processing. `ToArray()` alone cannot make an unsafe enumeration safe. The copy is shallow. Protect or copy mutable elements separately when needed. Check the enumeration guarantees of concurrent and PostSharp collection types individually.

LINQ is acceptable in single-threaded, clear, non-critical code.  When optimizing a path for concurrency or predictable performance, replace LINQ chains with explicit `for` or `foreach` loops whose materialization and mutation behavior is apparent.  Do not assume that ordinary LINQ-to-Objects operations are thread-safe.

Avoid materialization that provides no benefit.  `ToArray()` and `ToList()` themselves enumerate and allocate.  Use them when a snapshot, stable count, index-based access, or protection against concurrent mutation justifies the cost.

Validate collection references, counts, and individual elements.  When the method requires at least one element to do useful work and a `Length` or `Count` is directly available, reject `<= 0` before iteration.  Skip unusable elements when the operation can produce a meaningful partial result.  If no useful elements remain, return the documented empty/default value.

#### Deterministic execution under concurrency

A `Pipeline`, `Playbook`, `Chain` or `FallbackChain` can process batches, validate records and access data. A task, thread or asynchronous API changes how work runs. It does not change the [workflow's completion rule](#choosing-a-workflow).

- **Start with the sequential contract.** Specify ordering, prerequisites, cancellation, failure precedence, retry limits, resource ownership and transaction boundaries. Specify which effects are forbidden after a stop.
- **Parallelize independent work only.** Bound the number of active operations to the available CPU, connection pool or service capacity. Give each worker its own state. Share only immutable data or deliberately synchronized services. Keep UI operations and apartment-bound COM objects on their owning threads.
- **Combine results deterministically.** Retain input position or business priority. Observe failures from every started task. On cancellation, stop admitting work, signal cooperative cancellation, account for outstanding operations and complete cleanup. Never let completion speed select the business result.
- **Use asynchrony deliberately.** Prefer straightforward synchronous code for short local work. Use asynchronous I/O where waiting for a network, database or other enabler would block useful work. Offload expensive computation when responsiveness warrants it. Keep the affected call path explicit, await required work and avoid blocking a UI thread waiting for a continuation that needs that thread.
- **Verify the benefit.** Compare latency, throughput, peak memory or responsiveness against the sequential version with realistic inputs. Include cancellation, slow dependencies and out-of-order completion in the comparison. Retain the simpler implementation when concurrency has no meaningful benefit.

#### Iterators and the lifetime of work

Prefer `yield return` and `yield break` for an `IEnumerable<T>` when the caller can stop early, results are independent or streaming avoids a large allocation. Execution of an iterator body starts when enumeration advances. A guard or exception handler outside the iterator may therefore run at a different time than expected.

When validation must occur at the call, use an ordinary method that validates and returns the sequence produced by a separate private iterator. Give the iterator its own safe inputs. Keep the source alive for the duration of enumeration and ensure that early disposal releases it. Never suspend at a `yield return` while holding a shared lock. In C# 7.3, keep `yield return` out of `catch`, `finally` and the `try` portion of a `try`/`catch`. A focused read operation can handle a recoverable failure before control reaches the yield.

Materialize under appropriate protection when consistency, repeated access, all-or-nothing validation or resource lifetime requires it. A live database reader must not escape its owning connection. Do not run the same enumerator concurrently. A producer that emits a prefix before discovering a failure must have a contract that allows partial results.

### Strategy, Template Method, Chain, FallbackChain, Pipeline, and Playbook Patterns

Use these patterns to make stable responsibilities explicit and independently replaceable, not to decorate ordinary control flow with architecture terminology.

#### Pattern-selection decision

Use the [workflow decision table](#choosing-a-workflow) when selecting a pattern. Carry its completion rule into the implementation, XML documentation and tests.

- Use a **Strategy** when the client selects one named behavior from a discrete family and only that behavior executes for the request.
- Use a **Chain** when a request proceeds through two or more ordered `Link` objects and the chain succeeds only when the required links succeed according to the chain contract. The first blocking/failing link normally terminates the chain.
- Use a **FallbackChain** when two or more ordered `Approach` objects are alternatives. Stop at the first acceptable success in canonical order. Advance only on an outcome that permits another attempt. Report exhaustion when all eligible approaches have failed or declined. Preserve cancellation or another terminal outcome immediately.
- Use a **Pipeline** when two or more ordered `Step` objects form a workflow that progressively transforms, validates, acquires, publishes, or persists state. A Pipeline normally continues through its prescribed steps and stops early only when the workflow is blocked, cancelled, or cannot safely proceed.
- Use a **Playbook** when two or more ordered `Algorithm` objects interpret or derive an answer from a shared Context. A Playbook may terminate before every Algorithm executes once the Context contains a conclusive answer or a documented terminal condition.

Do not create a Pipeline, Playbook, Chain, or FallbackChain for one action. Use a focused component instead. Do not convert a parser/state machine into a Pipeline merely because it has many cases; state-machine transitions or opcode/command dispatch are generally better represented by state/Strategy/dispatcher components. Do not convert unrelated methods into one workflow merely because they share a large class.

#### God Methods and God Classes

A God Method or God Class is a strong refactoring signal when it contains multiple independently nameable responsibilities. Apply SRP by moving responsibilities **outward**. A class with three public methods and forty private helpers is not automatically cleaner than the original God Class.

When a large method already performs two or more ordered operations over shared evolving state, prefer a Pipeline/Playbook/Chain/FallbackChain when the pattern-selection rules fit. When the large class mixes independent domains, split those domains into focused services/modules first; only then introduce orchestration where a real ordered workflow remains. Preserve narrow contracts so future implementations can be replaced without changing callers.

#### Canonical workflow-family construction order

When introducing a new workflow family, prefer this dependency-ready construction sequence:

1. Define the enum that identifies the Steps, Algorithms, Links, or Approaches in a `.Constants` module.
2. Define the Context interface in an `.Interfaces` module.
3. Implement the Context in the concrete Context module.
4. Add the Context factory.
5. Define and implement the Context validator and its factory.
6. Define the unit interface.
7. Add an abstract Template Method base class only when multiple units genuinely share cohesive behavior or dependencies.
8. Implement one concrete unit per responsibility.
9. Add one fluent factory/accessor per concrete unit when the repository convention calls for it.
10. Add the enum-selector factory whose `switch` maps the enum to the unit interface.
11. Define the top-level orchestration interface.
12. Implement the Pipeline, Playbook, Chain, or FallbackChain.
13. Add the orchestration factory/accessor.
14. Update callers to consume the top-level interface/factory rather than concrete units.
15. Add targeted tests around unit behavior, Context readiness, canonical order, stopping semantics, and resource/lifetime behavior when those tests materially improve confidence.

Keep project references acyclic. A documentation-only `cref` is not a sufficient reason to introduce an undesirable project reference; use `<c>...</c>` when necessary to keep dependency direction clean.

#### Context design

A Context is a runtime workflow state carrier. It should contain only facts that participating units need to read or produce, such as validated inputs, intermediate results, decisions, ownership tokens, bounded callbacks, or final outputs.

Context rules:

- Expose a narrow `I...Context` interface.
- Document whether each mutable property is an initial input, intermediate value, final output, or ownership/lifetime value when that distinction is not self-evident.
- Create Context instances through the normal `MakeNew...` factory when construction is nontrivial or repository consistency benefits from it.
- Do not put unrelated services into the Context merely so Steps can find them. Shared services belong on unit/base dependencies obtained through narrow interfaces/factories or passed deliberately when the architecture requires instance injection.
- Do not put UI controls into a Context unless the workflow itself is explicitly a UI workflow and the control/window contract is the narrowest legitimate enabler boundary.
- Do not persist a runtime Context merely because the product has persisted model objects. Runtime workflow state and persisted model state are different responsibilities.
- Keep one orchestrator as the default writer/owner of mutable Context progression. If several workers may mutate independent Context regions concurrently, document and enforce that ownership explicitly.
- Do not expose a live mutable collection to concurrent units. Use a concurrent collection when shared mutation is actually required, or materialize a stable snapshot before parallel/read-only processing.

#### Stage-specific Context validation

A whole-context `IsValid(...)` operation is insufficient when later stages require facts that earlier stages have not produced yet. Context validators therefore expose named readiness operations such as `CanCreateTransport(...)`, `CanReadHeader(...)`, `CanPublishResults(...)`, or another domain-specific form.

Each stage-specific readiness operation validates exactly what must already be true **before that stage starts**. It must not require outputs that the stage itself is responsible for producing and must not require values belonging only to a later stage.

When the validator convention requires logging and `Silent` paths:

- provide both forms for each callable readiness operation;
- keep their validation semantics identical;
- make silence transitive through dependencies and exception handling;
- use the logged form at diagnostically meaningful orchestration boundaries; and
- use the `Silent` form inside hot loops, candidate scans, or subordinate checks when the enclosing orchestrator already owns the useful diagnostic narrative.

#### Units and Template Method bases

Each `Step`, `Algorithm`, `Link`, or `Approach` interface exposes its enum identity and one focused execution operation against the Context interface. Prefer names such as `TryExecute(...)` when failure is an expected branch and `Execute(...)` when the domain convention already distinguishes failure through the Boolean result.

A shared abstract base class is appropriate when units share cohesive validation/dependency plumbing. Use the Template Method pattern and prefix overridable hooks with `On`. Do not create a base class merely to reduce a few repeated lines if inheritance would couple unrelated responsibilities.

Each concrete unit owns one reason to change. It should not know the full orchestration order, select the next unit, or perform work that belongs to another stage. The top-level orchestrator owns sequence and stopping semantics.

#### Enum identity and selector factories

Workflow-unit enums follow the normal xyLOGIX enum rules: ordinary members are alphabetized, no ordinary member receives an explicit numeric value, and `Unknown = -1` is last.

The enum declaration order is independent of execution order. The selector factory is the centralized location for the `switch` that maps an enum member to the corresponding interface implementation. Do not duplicate selector branches in callers or in the orchestration loop.

#### Canonical execution order

Every Pipeline, Playbook, Chain, and FallbackChain declares its canonical order as a plain `private static readonly <EnumType>[]` field:

- `StepOrder` for Pipeline Steps;
- `AlgorithmExecutionOrder` (or a clearer domain-specific equivalent) for Playbook Algorithms;
- `LinkOrder` for Chain Links; and
- `ApproachOrder` for FallbackChain Approaches.

Do not hide this order behind `IReadOnlyList<T>`, `Array.AsReadOnly(...)`, a property that allocates, or another wrapper whose only purpose is to obscure the prescribed sequence.

Document the field with the ordered units and the reason the order is semantically important. The top-level orchestration class-level `<remarks>` also explains the same order and the stopping/success rules using `<list type="number">` when appropriate.

#### Orchestrator execution

The top-level orchestrator owns the diagnostic narrative and the loop over canonical order. For each enum value it follows these steps.

1. validates that the enum value is usable when that validation is not structurally guaranteed;
2. obtains the unit through the selector factory and verifies that it returned a usable implementation of the expected contract;
3. confirms the Context is ready for that unit using the appropriate stage-specific validator contract;
4. executes the unit;
5. updates/observes only the state needed to determine the next orchestration action; and
6. applies the pattern-specific stop rule.

Do not let a unit recursively invoke the next unit. Do not let callers manually reproduce the orchestration order. Do not continue a Pipeline/Chain after a blocking failure merely to obtain more log entries. Do not make a FallbackChain fail merely because an earlier Approach declined if a later Approach can legitimately succeed. Do not make a Playbook continue after a conclusive terminal answer unless the contract explicitly requires post-decision algorithms.

Preserve useful Context evidence when a workflow fails. Failure cleanup should release resources whose ownership cannot escape the failed workflow, but it should not erase diagnostics/intermediate facts that the caller needs to understand what happened.

#### Caller contract

A normal caller should:

1. obtain/create the Context through its interface/factory;
2. populate only the initial inputs it owns;
3. obtain the top-level Pipeline/Playbook/Chain/FallbackChain through its interface/factory;
4. invoke the orchestration operation once; and
5. inspect the documented final outputs/terminal state on the Context.

The caller can supply business inputs or choose a top-level strategy. The orchestrator owns selection of individual workflow units and their canonical order. Keep construction and coordination of concrete Steps, Algorithms, Links and Approaches inside the corresponding factories, orchestrators and focused tests.

#### Concurrency, parallelism, and `async`/`await`

Apply the [concurrency rules](#deterministic-execution-under-concurrency) to the units and to the batch that invokes them. Parallelism across independent records leaves the dependencies within each record intact.

Default workflow execution is sequential because canonical order, Context mutation, and diagnostic evidence are normally order-sensitive. Introduce parallelism only when two or more units are truly independent, their inputs are immutable or independently owned, the performance gain is meaningful, and a deterministic join/merge contract exists. Materialize a stable snapshot before parallel enumeration of mutable non-concurrent source collections.

Do not add `async`/`await` merely because a Pipeline is called a workflow. Use dedicated worker threads, producer/consumer queues, synchronous enabler calls on an already-background worker, or another simpler mechanism when that preserves the application's architecture. Use `async`/`await` when the actual enabler is naturally asynchronous and the benefit justifies propagation, such as network/REST operations or an API whose correct contract is inherently asynchronous.

A WinForms View never becomes the parallel-work coordinator merely because it needs to display progress. Background work reports state through an interface/event/callback boundary and presentation is marshaled to the UI thread.

#### Native/Win32 workflow boundaries

Raw P/Invoke declarations, Win32 structures, native constants, safe-handle classes, and closely-related native lifetime code belong in a `.Win32` module family when the subsystem has a meaningful platform boundary. Higher-level workflow units depend on a narrow interface such as a session/transport abstraction and use factories to obtain the implementation.

A `.Win32` module may own native resource synchronization and platform-specific creation/teardown because those behaviors are inseparable from safe ownership of the handles. It must not absorb application presentation, workflow policy, parsing, rendering, or diagnostic-session orchestration merely because those features eventually use the native resource.

#### Windows Forms thread ownership

A `Form` or `Control` owns its Windows Forms state on the thread that created its handle. Except for framework members explicitly documented as thread-safe, access WinForms controls only on that UI thread. Use `InvokeRequired` plus `BeginInvoke`/`Invoke` as appropriate for .NET Framework code, or a UI-thread timer/message-pump handoff when coalescing background notifications is preferable.

A false `InvokeRequired` before a usable window handle exists does not prove that a worker is on the UI thread. Publish a UI synchronization context after initialization or wait until the Form has a valid handle before marshaling work. Account for disposal and shutdown between scheduling and execution. A preliminary check alone cannot guarantee the control will remain available.

Background terminal/file/network workers may update UI-independent models protected by their own synchronization contracts. They may set atomic flags or enqueue immutable notifications for later UI consumption. They must not read or write control properties merely because a debugger sometimes permits the access without an exception.

#### Temporary diagnostic amplification during fault isolation

During an active defect investigation, it is acceptable and often desirable to temporarily make the affected subsystem significantly more verbose. Instrument the boundary where the failure is uncertain and record the values that discriminate competing hypotheses: sequence numbers, thread IDs, process IDs, creation flags, return codes, elapsed timings, bounded queue depths, escaped control characters, bounded hexadecimal byte samples, parser state, cursor position, visible-cell counts, and lifecycle transitions as appropriate.

Diagnostic amplification rules:

- keep the additional logging concentrated on the failing path;
- bound payload samples and counters so logging cannot become an unbounded memory/I/O problem;
- escape control characters before logging so invisible terminal data is diagnosable;
- avoid logging sensitive payload contents when metadata or a redacted sample is sufficient;
- never change functional behavior solely to make a diagnostic line appear;
- do not create a class or method whose only responsibility is one logging statement; and
- once the defect is localized and the fix is demonstrated, remove/reduce the temporary noise in a follow-up transaction and retain only durable production diagnostics.

### Singletons and Factory Naming

Choose the lifetime deliberately. A Singleton Service can maintain shared state on behalf of many callers. Keep per-call outputs, pending exceptions, cancellation, current rows and temporary selections out of singleton fields. A single instance does not serialize access to mutable members. Define synchronization at the service that owns the invariant.

A singleton concrete class exposes an interface-typed `Instance` property.  Its constructor is non-public and decorated to suppress unnecessary constructor logging where appropriate.

A static `GetXxx` factory normally provides an interface-typed accessor. A simple unpaired accessor can be a direct read under the existing repository contract.

```csharp
[DebuggerStepThrough]
[return: NotLogged]
public static IXxx SoleInstance()
{
    IXxx result = Xxx.Instance;
    return result;
}
```

#### Paired singleton accessors

When a factory offers the following pair, both access the same instance. The ordinary method handles acquisition failure using the repository's diagnostic writer and returns its default. The silent method has no acquisition catch and lets its caller decide how to recover. The expression body is deliberate.

```csharp
[DebuggerStepThrough]
public static IXxx SoleInstance()
{
    IXxx result;

    try
    {
        result = Xxx.Instance;
    }
    catch (Exception ex)
    {
        // dump all the exception info to the system console
        LibraryDiagnostics.WriteExceptionDetails(ex);
        result = default;
    }

    return result;
}

[DebuggerStepThrough]
public static IXxx SoleInstanceSilent()
    => Xxx.Instance;
```

Silence controls output. It does not imply that an exception is swallowed. Keep first access quiet too. A silent validator that promises a default on failure must handle an acquisition exception at its own recovery boundary. Do not change a global logging switch for the duration of a call.

#### Fresh instances and fluent construction

A factory that creates new objects is commonly named `MakeNewXxx`.  Choose its fluent entry point from the actual construction contract:

- Use `FromScratch()` only when construction genuinely begins from a parameterless empty/default state.
- When a required constructor value exists, make that value the first semantic phrase, such as `ForMemberNamed(...)`, `ForActionList(...)`, `ForDisplayName(...)`, `ForWindowHandle(...)`, `FromPath(...)`, or another domain-specific equivalent.
- When one factory call can completely describe construction, return the finished object directly rather than manufacturing a builder.
- When several inputs must be accumulated, return narrow stage-specific builder interfaces as appropriate and let the final semantically meaningful method return the finished object.
- Do not add a generic `Build()` terminal method when the final required semantic input can itself complete construction.
- A `FromScratch()` member that merely invokes the parameterless constructor of a .NET Framework class, or a straightforward builder around one, should normally be a direct expression-bodied member without `try`/`catch`, a ceremonial `result` variable, or conditional access.

Fluent builders may wrap framework-owned classes as well as xyLOGIX-owned classes when the abstraction gives constructor inputs meaningful names, centralizes repeated constructor knowledge, or materially improves call-site maintainability.  Framework classes do not need to implement xyLOGIX interfaces; the builder itself may expose narrow interfaces while the terminal stage returns the framework type required by the API boundary.

When several built objects are assembled into a collection, prefer one descriptively named local variable per built object before entering the collection-building chain.  Intermediate collection methods may use names such as `WithItem(...)`; the terminal method should make completion explicit, such as `AndFinalItem(...)`, and return the completed collection directly.

Prefer a method name that completes the type name naturally. `DefaultCommandLineInfoCreator.Create<TCommandLineInfo>(…)` already states the purpose. Avoid repeating the noun phrase in the method name. When obtaining the service itself can emit diagnostics, supply a genuinely silent acquisition path for silent callers and verify it on first use.

A singleton strategy factory commonly uses `GetXxx.ForType(...)`, `ForMode(...)`, or `ForFormattingMethod(...)`.  A factory that creates new strategy instances uses `MakeNewXxx.OfType(...)` or similar wording.

### Windows Forms and UI/UX Conventions

xyLOGIX desktop UI follows classic Windows conventions, with the 1995 Microsoft Windows User Interface Guidelines and Windows 3.1 behavior serving as important references.

#### Form base types and MVP

Windows Forms and dialog boxes should derive from `xyLOGIX.UI.Dark.Forms.DarkForm` in dark-theme projects.  Interfaces implemented by forms should inherit the xyLOGIX `IForm` abstraction when that is the module's established pattern, leaving the form-specific interface focused on application behavior.

Use Model-View-Presenter when a form contains meaningful orchestration or business interaction.  The form is the view, the presenter coordinates the workflow, and the model owns data access or domain interaction.  Business policy does not belong in control event handlers.

A form that uses MVP commonly has a `MyForm.Presenter.cs` partial-class file containing its `Presenter` property and `InitializePresenter` method.  Inspect all partial files before deciding that presenter behavior is missing.  Such additional partial-class files are additive and do not replace the mandatory Form source-family triplet described below.

#### Mandatory Form source-family triplet

Every concrete Windows Forms `Form` in every xyLOGIX project, including every dialog box, must exist as the normal Visual Studio Form source family:

- `MyForm.cs`;
- `MyForm.Designer.cs`; and
- `MyForm.resx`.

The three files are one logical UI artifact with deliberately separated ownership.  `MyForm.cs` is the hand-authored View source.  It owns constructors, public/interface-facing properties and events, event-handler behavior, View-specific behavior, and calls to `InitializeComponent()`.  `MyForm.Designer.cs` is Designer-owned infrastructure.  It owns the control/component fields, the `IContainer` field when one is required, the normal `Dispose(bool)` implementation, `InitializeComponent()`, and the property/layout/event-wireup statements that the Windows Forms Designer serializes.  `MyForm.resx` is the form-scoped Designer resource companion and owns binary/serialized resources used by that Form.

Do not collapse these responsibilities into one `.cs` file.  In particular, do not place `InitializeComponent()`, Designer control declarations, the `components` container, Designer-generated `Dispose(bool)`, or large blocks of control construction/layout assignments in the hand-authored Form file.  A generated dialog is still a Windows Forms Form and follows the same three-file structure as a Form created interactively with Visual Studio.

Additional partial files are permitted when they represent a real additional responsibility, such as `MyForm.Presenter.cs`; they never make either `MyForm.Designer.cs` or `MyForm.resx` optional.  The form-scoped `.resx` is also distinct from the project's `Properties/Resources.resx`: the former belongs to Windows Forms Designer serialization, while the latter may remain the project's localization/resource catalog according to repository policy.

The Visual Studio project system must recognize the triplet as one Form family.  The canonical legacy C# project semantics are equivalent to:

```xml
<Compile Include="MyForm.cs">
  <SubType>Form</SubType>
</Compile>
<Compile Include="MyForm.Designer.cs">
  <DependentUpon>MyForm.cs</DependentUpon>
</Compile>
<EmbeddedResource Include="MyForm.resx">
  <DependentUpon>MyForm.cs</DependentUpon>
</EmbeddedResource>
```

The XML shown above describes the required relationship; it is not a mandate to hand-edit project XML.  When the IDE/project system can establish the relationship, let Visual Studio own the exact persisted project-file representation.

#### Standard xyLOGIX Form icon

Every xyLOGIX Windows Forms `Form` has the standard `newxylogix.ICO` artwork assigned to its `Icon` property.  This rule applies even when `ShowIcon` is `false`, `ShowInTaskbar` is `false`, the border style is `FixedDialog`, or the icon is otherwise not visible on the current presentation surface.  Visibility and identity are separate concerns.

Follow the ordinary Windows Forms Designer representation demonstrated by established xyLOGIX Forms: serialize the icon into `MyForm.resx` under the `$this.Icon` resource name, create/use a `System.ComponentModel.ComponentResourceManager` in `InitializeComponent()`, and assign the Form's `Icon` property from `resources.GetObject("$this.Icon")`.  Do not move this Designer-owned assignment into the hand-authored constructor merely to avoid the `.resx`/Designer relationship.

Dialog boxes always set `ShowIcon = false`.  The `Icon` resource remains assigned for Form identity and consistency even though the dialog's caption bar does not display it.

#### Dialog contracts and lifecycle

Every reusable modal or secondary dialog should ordinarily have a dedicated View interface, such as `ICreateEventHandlerDialog` or `IWizardButtonSettingsDialog`.  The concrete dialog implements that interface directly, and the interface derives from `IForm` when `IForm` is the established module-level Form abstraction.  Callers receive or pass the interface whenever the required API permits it; crossing a WinForms API boundary that explicitly requires a concrete `Form` or another framework type is a legitimate boundary exception.

The dialog interface exposes semantic values and only those control references that are genuinely part of the UI-layer interaction contract.  Prefer semantic properties over having callers reach through controls to obtain text, check states, enum selections, or visibility choices.  When a property represents an editable dialog value, expose both getter and setter when callers legitimately need to seed and later retrieve that value.  Keep control exposure properties in the hand-authored Form source and interface, never in `.Designer.cs`.

Use the standard modal button model.  Configure affirmative and cancellation buttons with `DialogResult`, and set the Form's `AcceptButton` and `CancelButton` properties as appropriate.  Do not add a redundant Click handler simply to set `DialogResult` and close the Form.  Validation belongs at the close boundary rather than in an OK-button Click handler so that all affirmative close paths pass through one validation contract.

When validation is required, put the decision in `CanClose()` and invoke it from `OnFormClosing(...)`. Call the base implementation and preserve any existing cancellation. Treat a user request to cancel the dialog as an eager success in `CanClose()`. For an affirmative close, validate prerequisites in order. On failure set `e.Cancel = true`, show an owner-parented stop-error message, keep the Form open and restore focus to the control needing correction.

Initial focus and focus recovery occur only after the relevant control is capable of being activated.  Never set `ActiveControl` or call `Focus()` from `InitializeComponent()` merely to choose the starting control.  Use `OnShown(...)` for initial focus and guard focus-transfer helpers against `null`, disposed, and disabled controls.

If command-UI state is refreshed through `Application.Idle`, subscribe deliberately and detach deterministically when the Form closes or is disposed.  Static-event subscriptions must never extend a dialog's lifetime after dismissal.  Prefer direct control events when they express the dependency cleanly and avoid unnecessary polling.

For a repeatable `IEnumerable<T>` supplied to a dialog, a shift-left `Any()` gate may be used to reject an empty sequence before later population.  Do not remove such a gate merely because the population path will subsequently enumerate the same sequence.  If the enumerable is single-pass, stateful, side-effectful, volatile, or expensive to restart, choose one-pass processing or one deliberate snapshot instead.

Dialog code remains UI-thread-affine.  Do not introduce parallelism or `async`/`await` merely to manipulate control state.  Background or asynchronous work is justified only for a real external or long-running enabler and must marshal resulting presentation changes back to the dialog's UI thread.

##### Applying the dialog rules

The maintained `CreateEventHandlerDialog` illustrates how the rules work together.

- `TryPopulateCurrentEventName(...)` returns its controlled `result` so a successful selection stays successful.
- Keep the useful `Any()` gates on repeatable inputs. For a one-shot source, process it once or take an owned snapshot.
- `InitializeValues(...)` stops immediately when `TryPopulateEventsToHandleCheckedListBox(...)` reports failure. Downstream count checks still protect their own uses.
- Detach `Application.Idle` when the dialog closes. Ensure the disposal path also handles a subscription that is still active.

#### Fixed dialogs

Do not add a `MenuStrip`, `ToolStrip`, or `StatusStrip` to a form whose `FormBorderStyle` is `FixedDialog`.

#### Control naming

Name Designer control fields in lower camel case with a mandatory control-type suffix, such as `saveButton`, `projectComboBox`, `optionsTabControl`, `generalTabPage`, and `cloneNameTextBox`.  Windows Forms control fields never use the ordinary xyLOGIX leading-underscore field convention; use `eventHandlerMethodNameTextBox`, not `_eventHandlerMethodNameTextBox`.  Button names include both the action and object when that distinction is useful; avoid vague names such as `addButton` when `addTextEditorButton` is possible.

#### Button sizing and text

Every `System.Windows.Forms.Button` on a dialog box uses `87 x 26` pixels unless a documented product constraint requires a different size. Preserve deliberate maintainer-authored alignment. Forms use Segoe UI 9-point and `AutoScaleMode.Dpi` unless the product establishes another standard.

Use the established captions and mnemonic placement for OK, Cancel, Apply, Next, Browse, Add, Edit, Remove, Remove All, and Close buttons.  OK and Cancel buttons normally rely on `DialogResult` and should not receive redundant Click handlers.  Property-sheet Apply buttons and operational buttons do receive handlers.

#### Tab order

Tab order follows visual reading order from upper-left to lower-right and top to bottom.  A label with a mnemonic receives the tab index immediately before the control that it labels.  Controls inside a container have their own local tab order.

#### Control exposure and separation of concerns

Give a presenter semantic View operations such as `DisplayUsers(...)`, `ShowValidationFailure(...)` and `FocusInvalidSetting()`. The View implements them using its controls on the UI thread. When another UI component legitimately requires direct access to a control, keep the exposure property on the hand-written Form, outside Designer code. Do not let that control escape into the presenter or business logic.

Do not place business rules in the form.  The presenter gathers user choices, a policy validates them, an applicator updates the context, and an orchestrator coordinates the workflow.

#### Validation errors and focus recovery

Do not add a `Label` to an Options dialog or property sheet merely to display validation failures.  The validator's `ValidationFailed` event supplies the corrective message, the Presenter translates the failed rule into a View action, and the View calls the established owner-parented `Messages.ShowStopError(...)` overload.

The error message names the invalid setting and states the valid range, supported values, or required format.  After the user dismisses the message, select the page that owns the invalid setting and transfer focus to the editable control or command that can correct it.  A generic message such as "one or more values are invalid" is only an emergency fallback when no specific event was raised; it is not the normal validation experience.

Configuration-persistence failures and unexpected application errors also use an owner-parented stop-error message, but they remain distinct from rule validation.  They do not raise `ValidationFailed` merely to reuse UI plumbing.

#### Platform-owned font selection

When an Options dialog uses the standard Windows `FontDialog`, treat the platform picker as the authority for selectable installed fonts and point sizes.  Do not set product-specific `MinSize` or `MaxSize` values unless a real downstream renderer or protocol limit requires them.  Continue to apply substantive validation after selection: the requested font must be constructible, any required fixed-pitch policy must pass, and the point size must be finite and greater than zero.

#### Platform-owned folder selection

When a Windows desktop workflow asks the user to select a folder, use the modern Vista-style Windows shell folder-selection experience through the repository's established abstraction when one is available. In xyLOGIX code, prefer the `xyLOGIX.Core.Dialogs.FolderSelect*` family instead of introducing `System.Windows.Forms.FolderBrowserDialog` merely because it is convenient.

The folder-selection boundary should:

- be owner-parented whenever an owner exists;
- carry a concise task-specific title;
- initialize to the current valid folder when that improves continuity;
- treat Cancel as “leave the existing value alone”; and
- return/copy only a usable selected pathname.

Do not replace a working Vista-style picker with the legacy folder-browser tree unless an explicit compatibility constraint requires the old control.

### Testing Standard

Use NUnit for unit testing.  A concrete fixture normally corresponds to a concrete production class.  Share common test setup and behavior through abstract test base classes when multiple fixtures genuinely need the same service.

When the project uses the `xyLOGIX.Tests.Logging` module, derive fixtures from `LoggingTestBase` so PostSharp and log4net diagnostics are available during tests.

xyLOGIX uses a hybrid testing approach.  Write tests when the behavior is critical, subtle, regression-prone, security-sensitive, or difficult to verify manually.  Do not create low-value tests merely to achieve a coverage number.  Tests themselves must follow the same documentation, naming, fault-tolerance, and dependency standards where applicable.

#### Regression tests for shared algorithms

Capture the externally visible behavior before extraction. Exercise the rule directly at its owner and through each distinct consumer contract. Test shared decisions once in depth, then test the boundaries for correct selection, handoff and recovery. A repeated test of the same arithmetic tells us less than a test that catches a caller bypassing the rule.

| Boundary | Evidence to collect |
| --- | --- |
| Strategy | Values immediately below, at and above a decision boundary. Unknown and unsupported selectors. Failure to acquire the selected service. |
| Pipeline | Required order, missing prerequisites, cancellation, no dependent work after failure and the promised commit or rollback behavior. |
| Playbook | Evidence carried forward, an early conclusion, conflict handling and no conclusion after exhaustion. |
| Chain | All links pass. A middle link fails. No subsequent link is invoked. |
| Fallback Chain | A hit skips all later calls. A permitted miss advances. A terminal error stops. Exhaustion returns the promised result. |
| Lifetime | Separate results on repeated and concurrent calls, safe first access, ownership transfer, partial initialization and cleanup failure. |
| Observability | Verify that logged and silent validators agree with diagnostics enabled and disabled. Exercise silent first use. For the [paired singleton accessors](#paired-singleton-accessors), verify that an acquisition failure returns the ordinary accessor’s default and propagates from the silent accessor without output. |

Use controlled completion signals to force out-of-order work. Record which operations were attempted as well as the final answer. A test that asserts only the returned value can miss an unnecessary prompt or a duplicate write.

### Dead Code and Repository Hygiene

Do not retain dead classes, interfaces, methods, fields, events, resources, or factories solely because they once existed.  Source control preserves history.  Remove obsolete components after confirming that the new architecture no longer calls them.

Do not remove apparently unused event members, partial-class members, reflection targets, serialization members, aspect targets, or designer-wired handlers without checking the complete solution and generated wiring.

Avoid circular project references, stale package references, duplicate constants, and abandoned strategies.  Keep dependency direction intentional.

### Git, Issues, Pull Requests, and Commit Communication

Issue and pull-request titles are not commit messages and should not use Comprehensive Commit formatting.  Make them concise and descriptive.  Technical identifiers and file names may be enclosed in backticks when that improves clarity.

Follow the repository's commit-message instructions. A standard xyLOGIX message starts with a sentence-case subject of at most 72 characters. Begin with a present-tense verb and omit backticks. Leave a blank line, then write at least three meaningful top-level bullets in the past tense.

For a single modified file, use `Update <file name>`. If that exceeds 72 characters, write a concise descriptive subject instead of abbreviating the name. For a single added file, use `Create <file name>`. If that exact subject exceeds the limit, flag the conflict for the maintainer.

Keep commits scoped to the actual diff.  Do not claim unperformed cleanup, future work, or unrelated changes.

#### Scaffold first, implementation second

When a change creates a new project, module, or comparable source-code container, treat the structural scaffold and the functional implementation as two separate source-control phases.

First create the standard scaffold: the project file, standard metadata/resources, required project-level infrastructure, and other ingredients that establish the new project as a valid architectural container.  Commit that scaffold before adding the functional implementation.  The scaffold commit is a real checkpoint that answers the question, "what structure was added to the software system?"

After the scaffold commit, add or update the interfaces, constants, implementations, factories, tests, and other functional source that give the new project its behavior.  Commit that implementation separately.  The implementation commit answers the question, "what behavior was added inside the new structure?"

Within each phase, follow the repository's normal work-item or staged-diff grouping.  If the repository uses a command or tool that creates the intended staged Git diff, let that diff determine the file grouping rather than inventing an unrelated grouping.

Do not mix a completed implementation into the scaffold commit merely because all of the files can be generated at once.  Conversely, do not manufacture an artificial scaffold phase when the change does not create a new project/module or when the repository explicitly defines a different atomic delivery requirement.

This two-phase rule improves reviewability, retryability, and historical clarity: a maintainer can distinguish the architectural skeleton from the flesh and organs added afterward.

### Auditing algorithm ownership

An audit of individual classes is incomplete until we have compared the knowledge those classes contain. Start with the current authoritative solution and the behavior it must deliver. Treat older audits and change scripts as leads to verify against that source.

1. **Trace the operation.** Follow each public entry point through overloads, selectors, factories and implementations. Include initial values, missing inputs, silent paths, partial success, exceptions and cleanup. Check reachable projects and the interfaces at dependency boundaries.
2. **Search by behavior.** Look for repeated decisions, initialization flags, locks, lookup order, default construction, conversions, retries and recovery. Search for the lower-level API as well as the preferred wrapper. Compare differently named implementations and inline bypasses.
3. **Identify the reason to change.** Write down the one correction that would have to be repeated. Name its owner, all compatible consumers and any meaningful variation. Keep separate policies separate. A matching code fragment alone is insufficient evidence.
4. **Make the smallest complete change.** Reuse the existing owner or extract the common operation. Preserve each caller's decision, contract and observable effects. Remove superseded helpers, duplicated service acquisition and obsolete state only after checking every reference.
5. **Verify the result.** Repeat the search. Trace ordinary, silent and exceptional paths. Check dependencies, build and run focused regressions where available. Distinguish source inspection, compilation and executed tests. Record inaccessible dependencies and unverified paths.
6. **Close the loop.** Compare previous findings and the prior Change Transaction Script (CTS) with the actual files. Mark each item verified, still open, superseded or unverified. Keep enough evidence to reproduce the finding. A file's presence alone cannot prove the change took effect.

A useful finding fits in a few lines. For example, *Parse and the orchestrator independently acquire the default factory. A recovery change can miss a direct call. Route both through the creator and test initial creation, parser errors and exceptions in both modes.* After verification, retain that as a closed example rather than reporting it again as an open defect.

For an audit before a CTS, keep the report short. Lead with material behavior, affected components and the proposed correction. Carry the details forward and request approval for the next CTS unless that scope is already authorized. Review the actual staged changes in cohesive commits. Commit messages describe the software change and omit CTS identifiers.

### Documenting the design

Update the affected solution-level README, contribution guidance and development overview when a change alters the architecture, workflow or maintenance instructions. Check the solution's documentation entries, including Solution Items where used. Keep the development narrative grounded in the actual change history.

Whenever creating or revising the solution README, trace the project class graph from the source again. For a library, start with the public entry points. Show independent groups separately. Include repository-owned types and omit framework and third-party types from that graph. Verify each edge against the code and distinguish calls, construction, implementation and inheritance.

Put the legend **before** the first diagram that uses it. If the graph uses a star, explain up front that ★ marks a public entry point. Prefer small, linked Mermaid diagrams with short, consistently capitalized labels and a nearby key for exact C# names. Inspect the rendered diagrams at normal GitHub reading width for clipping, unintended wrapping and unreadable text. Split a crowded view before shrinking the labels. A successful syntax check alone does not establish readability.

### AI-Assisted Development and Code Handoff

AI assistance is a coding accelerator, not an authority over the repository.  The current source, repository guidance, maintainer instructions, and compiler remain authoritative.

When an AI assistant supplies C# source changes:

- Provide paste-in or paste-over code inline in a fenced block labeled `csharp`, unless the maintainer explicitly requests a downloadable artifact.
- Do not replace an inline-code request with an archive, patch, or generated-file link.
- Do not explain how to add files, references, or imports unless explicitly asked; Visual Studio, CodeMaid, and ReSharper provide those workflows.
- Preserve existing file headers and unchanged source faithfully.
- Generate the smallest amount of code required to solve the current problem while keeping each supplied snippet complete and buildable.
- Supply code in reference order.
- Do not treat cleanup-generated wrapping or indentation as a substantive change.
- Concentrate on behavior, APIs, logic, data flow, validation, exceptions, documentation meaning, and dependency direction.
- When a large change is naturally incremental, deliver it in coherent reference-ordered steps without abandoning completion of the current task.

The assistant should consult repository-level `CONTRIBUTING.md`, code instructions, current source, and ReSharper Live Template guidance before generating logged gates, validators, factories, result-variable methods, or exception paths.

#### Maintainer-authored source is authoritative

AI-generated source, a transaction payload, a tarball snapshot, and an earlier assistant response are never permission to erase later maintainer edits. For every affected path, start from the newest authoritative file contents known to exist and merge only the requested change.

If the maintainer edits a file between transactions:

1. preserve those edits unless the current request explicitly changes them;
2. treat the maintainer-edited file as the new base for any exact desired-state payload;
3. never recreate the file from an older AI-authored copy simply because that copy is easier to retrieve; and
4. if the current contents are unavailable, obtain them before generating a whole-file clobber.

This rule is compatible with progress-first clobbering: the transaction may still overwrite the authorized target with an exact audited payload, but that payload must already include every maintainer-authored change that remains in scope.

### ReSharper Live Templates and Pre-Cleanup Code Shape

When repository Live Template guidance exists, treat it as the canonical shape for generated logged methods, validators, result variables, guard clauses, collection checks, console output, Debug output, and exception paths.

Generate source in the repository's pre-cleanup Live Template style. Use `staticctorpssl` where the [PostSharp profile](#postsharp-logging-and-diagnostic-conventions) calls for it and the applicable `reqCond...` templates for logged guard conditions. Common conventions follow.

- Verbose pre-gate informational logging.
- Comprehensive one-line comments describing the gate and failure path.
- Error or warning logging on failure.
- Result logging before an early return when the template requires it.
- A blank line after each `DebugUtils.WriteLine(...)` call.
- Distinct patterns for logged and `Silent` methods.

Do not shorten these patterns merely because a compact equivalent would compile.  Consistency with the established template improves maintainability and diagnostic usefulness.

Preserve the applicable Live Template documentation as well as its attributes. Where the template calls for a static constructor, explain its initialization timing and the reason for suppressing tracing. For a public fresh-instance constructor use the established “Creates a new instance…” wording. Include logging-suppression remarks only when the suppression is present.

Treat cleanup-generated line wrapping and indentation as non-semantic.  The obligation is to preserve the template's content and contract; formatting tools may reflow it afterward.

### Engineering Judgment and Narrowly Tailored Exceptions

The rules in this Manifesto establish the default standards for designing, implementing, documenting, reviewing, and maintaining xyLOGIX software. They are intended to promote consistency, reliability, maintainability, fault tolerance, and architectural clarity. They are not intended to override sound engineering judgment when the requirements of a particular piece of code demand a different approach.

A rule in this Manifesto may be bent or, when genuinely necessary, broken when strict compliance would conflict with a specific technical requirement such as thread safety, atomicity, reentrancy, memory visibility, correctness under concurrent access, security, interoperability, platform behavior, resource lifetime, data integrity, or another demonstrable engineering concern.

Any such exception must be evaluated on a case-by-case basis. The existence of an exception in one component does not establish a general exception for other components, even when the code appears superficially similar.

A deviation is warranted only when the normal xyLOGIX convention would be incorrect, unsafe, misleading, or materially less reliable for the particular operation being implemented. Personal preference, convenience, novelty, fashion, or a desire to use a newer technique are not sufficient reasons to disregard the Manifesto.

When a deviation is necessary, it must be limited to the smallest degree and narrowest scope required to satisfy the applicable technical requirement. Every unaffected xyLOGIX convention must remain in force. A localized exception must not be used as justification for abandoning unrelated documentation, logging, validation, architectural, naming, fault-tolerance, or code-organization standards.

Thread safety must be evaluated according to the actual behavior of the data structures, execution paths, and operations involved. Calling `ToArray()` or otherwise creating a collection snapshot may reduce exposure to changes made during later processing, but a snapshot does not automatically make access to the source collection thread-safe. Snapshot creation itself may be unsafe if another thread can mutate a collection that does not support concurrent enumeration.

When code is expressly required to be thread-safe, the implementation must use the mechanism that correctly addresses the actual concurrency problem. Depending on the circumstances, this may require an appropriate concurrent collection, immutable state, copy-on-write behavior, atomic operations through `Interlocked`, synchronization primitives, controlled ownership, message passing, thread confinement, or another narrowly selected mechanism. The mechanism should be no broader or more intrusive than necessary.

Likewise, use of `Interlocked` does not automatically make an entire method, object, or collection thread-safe. `Interlocked` protects only the specific atomic operation to which it is applied. Compound operations, check-then-act sequences, enumeration, updates involving multiple fields, and invariants spanning multiple values may require a different design.

When ReSharper reports `InconsistentlySynchronizedField` for a field that is intentionally accessed through a combination of a synchronization lock and `Volatile`/`Interlocked` operations, first verify that the actual invariant is thread-safe.  If the design is correct and the warning exists only because the analyzer cannot model that mixed synchronization strategy, a narrowly-scoped `[SuppressMessage("ReSharper", "InconsistentlySynchronizedField")]` may be applied to the affected class or member.  Do not change a correct synchronization design merely to silence the analyzer, and do not use the suppression to hide a genuine race.

Fault tolerance must not be implemented in a manner that conceals data corruption, violates an invariant, produces a misleading result, or allows an unsafe operation to continue. Returning a default value is preferred when doing so is meaningful and safe. When continuing would be more dangerous than failing, the implementation may reject the operation, surface the failure through an appropriate contract, or use another behavior justified by the circumstances.

Security requirements take precedence over stylistic conventions. Input validation, bounds checking, resource limits, path validation, type validation, authorization checks, cryptographic requirements, and protection against malformed or hostile input must be implemented according to the actual threat model. A convention must not be followed mechanically when doing so would create or preserve a security weakness.

Performance concerns may justify a deviation only when the relevant cost is material, measurable, or clearly unavoidable in the execution path under consideration. Premature optimization is not sufficient justification. When performance and a general convention conflict, correctness, safety, and maintainability remain the primary concerns unless the software's explicit requirements establish otherwise.

A non-obvious deviation should be documented close to the affected code when future maintainers would otherwise be likely to "correct" the implementation back into an unsafe or incorrect form. Such documentation should explain the technical reason for the exception, not merely state that the code is unusual.

Tests should verify the technical requirement that justified the deviation whenever practical. For thread-safe code, this may include tests for concurrent access, repeated execution, race-sensitive state transitions, idempotency, or preservation of invariants. A test that exercises only the single-threaded path is not sufficient evidence that a concurrency-specific implementation is correct.

If the technical condition that required an exception later ceases to exist, the code should be reconsidered and, when appropriate, brought back into alignment with the standard xyLOGIX convention.

The governing principle is therefore:

Apply the Manifesto by default. Deviate only when the particular code requires it. Make the smallest deviation necessary. Preserve every unaffected rule. Prefer correctness, safety, security, and demonstrable reliability over mechanical conformity.

## Pre-Commit Engineering Checklist

Use the applicable checks for the component being changed. Item numbers 1–62 continue the Revision AA checklist. Items 63–74 cover shared algorithms, their callers and the cases that need explicit verification across revisions.

### Project, source and contracts

1. The code is compatible with C# 7.3 and .NET Framework 4.8.
2. The existing header and namespace are preserved.
3. No circular project dependency has been introduced.
4. Code appears in reference order.
5. Every code entity has appropriate XML documentation.
6. XML documentation uses fully qualified, semantically correct cross-references without forcing circular dependencies.
7. PostSharp-instrumented code uses `[NotLogged]` and `[return: NotLogged]` appropriately, including `out` and `ref` parameters.
8. Every property accessor has `[DebuggerStepThrough]`.

### Validation and behavior

9. Method inputs are validated eagerly and independently.
10. Indexes, lengths, counts, enum values, paths, and intermediate results are checked before use.
11. Failure paths honor their contracts. Collection results normally remain non-null and empty on a handled failure. XML documentation agrees with the code, and cancellation is preserved.
12. Every exception log call has the required preceding comment.
13. Logged gates follow the appropriate ReSharper Live Template pattern.
14. No local function, region, needless one-line logging helper, or dead code was introduced.
15. Collection enumeration and materialization are deliberate.
16. Events are raised through protected virtual invocators and are not declared without use.
17. Enum members follow the ordering and `Unknown = -1` convention unless compatibility requires another layout.
18. UI code respects MVP and established Windows dialog conventions.

### Workflow, documentation and delivery

19. `Pipeline`, `Playbook`, `Chain`, and `FallbackChain` components use a plain private static readonly enum array for their canonical order and document that order consistently.
20. Every callable validator operation has a corresponding logged/`Silent` pair with equivalent validation semantics.
21. Validator entry points begin validation immediately rather than merely forwarding the whole operation to their twin or to one catch-all helper.
22. `Silent` validation paths remain silent transitively, including the subordinate validators, providers, resolvers, parsers, and other dependencies they invoke.
23. Hot or repetitive validation paths use silent validation when per-item diagnostics would create noise without adding useful information.
24. XML documentation explains semantic purpose, correct usage, alternatives, failure behavior, side effects, lifetime, and concurrency concerns where relevant rather than narrating the implementation body.
25. Related public entry points document when a caller should choose one policy or mode instead of another.
26. If a new project or module was created, its standard scaffold was committed before the functional implementation was added and committed.
27. Intentionally generated or standardized `AssemblyInfo.cs` files preserve project-specific metadata semantics and use the standard comment/presentation conventions.
28. Applicable constructor documentation follows the repository's Live Template content, not merely its attributes.
29. Tests cover critical or regression-prone behavior where necessary.
30. ReSharper and CodeMaid formatting changes are not mistaken for behavioral changes.

### Diagnostics, collections and safety

31. Static constructors preserve required initialization, follow the repository's cleanup rules and use `staticctorpssl` where applicable.
32. In PostSharp projects, concrete `*Core` and `*Silent` methods suppress automatic tracing and omit routine log-file diagnostics. Abstract and interface method declarations carry no `Log` exclusion.
33. Normally logged methods contain meaningful internal gate/activity/failure/success diagnostics rather than relying solely on PostSharp call tracing.
34. Collection operations that require at least one element gate `Length <= 0` or `Count <= 0` before iteration when that cardinality is directly available.
35. All-elements-pass `foreach` loops use `continue`/`break` and accumulator state rather than returning from inside the loop body.
36. Callers do not duplicate element validation that is already owned by the validator immediately invoked afterward.
37. Consumers of shared `IDataValidator`-based services reference `xyLOGIX.Validators.Data.Interfaces`. Established standalone contracts retain their own dependencies.
38. ReSharper synchronization suppressions are used only for verified analyzer false positives, never to conceal an actual race.
39. In the shared validator architecture, each `IXXXValidator` derives from `IDataValidator`, and logged failures raise `ValidationFailed` with a corrective message.
40. Options dialogs present validation failures with owner-parented stop-error messages rather than inline validation labels, then focus the setting that must be corrected.
41. Standard Windows font selection is not narrowed by arbitrary product-specific point-size limits; selected sizes need only satisfy real renderer constraints and remain finite and positive.
42. Ordinary value returns use `return result;` and restore provisional values on fall-through where necessary. Iterators, task-returning methods, accessors and trivial parameterless construction follow their documented contracts.

### Architecture and runtime ownership

43. God Methods and God Classes have been evaluated for responsibility extraction outward into cohesive services, Actions, strategies, workflow units, validators, factories, Presenters, documents/models, or other independently-owned components rather than merely being subdivided into a forest of private helpers.
44. Each workflow has at least two meaningful units. A Pipeline advances through required stages, a Playbook interprets evidence, a Chain requires every link to pass and a Fallback Chain tries alternatives in priority order until one succeeds or a terminal outcome intervenes.
45. Every workflow Context is interface-backed, transient, purpose-specific runtime state; it contains only workflow facts/intermediate products/outcomes/narrow callbacks and is not a service locator, dependency-injection container, persisted configuration model, or miscellaneous property bag.
46. Mutable workflow Context ownership is explicit, normally single-orchestrator/sequential, and any parallel mutation has independent state plus deterministic join semantics.
47. Workflow Context validators expose stage-specific readiness operations that validate only the prerequisites for the next unit, and logged/`Silent` variants remain semantically equivalent and transitively silent where applicable.
48. Workflow callers invoke the top-level orchestration contract with a populated Context and do not manually choreograph concrete Steps, Algorithms, Links, or Approaches outside the orchestrator.
49. Raw Win32/P/Invoke declarations, native structs/constants, SafeHandle implementations, and closely related native lifetime ownership reside below domain/application code in an appropriate `.Win32` module when a meaningful native boundary exists.
50. Windows Forms controls and forms access thread-affine presentation state only on their creating UI thread; background workers manipulate UI-independent state and marshal presentation requests through supported WinForms mechanisms.
51. Temporary diagnostic amplification used for active fault isolation is bounded to the smallest useful subsystem, records decisive state rather than unlimited payloads, and is explicitly reduced or removed after the defect is localized and the fix is demonstrated.

### Windows Forms and public interfaces

52. Every concrete Windows Forms `Form` is represented by its `.cs`/`.Designer.cs`/`.resx` source-family triplet, Designer-owned initialization/layout code is kept out of the hand-authored Form file, and the Form's `Icon` is the standard `newxylogix.ICO` artwork even when icon/taskbar display is disabled; every dialog box also has `ShowIcon = false`.
53. Every reusable dialog box ordinarily implements a dedicated narrow interface, and that interface derives from `IForm` when `IForm` is the established module-level Form abstraction.
54. Dialog interfaces expose semantic values needed by callers; editable input/output values use getter/setter properties when callers seed and later retrieve the same value, and WinForms control references are exposed only for legitimate UI-layer interaction.
55. Windows Forms control fields use lower camel case plus a meaningful control-type suffix and never use a leading underscore, while ordinary private non-control fields continue to follow the repository's underscore convention.
56. Standard modal OK/Cancel/Close buttons use `DialogResult`, `AcceptButton`, and `CancelButton` semantics without redundant close-only Click handlers; cancellation bypasses affirmative validation.
57. Dialog close validation is centralized at the close boundary, validation failures use owner-parented stop-error feedback and focus recovery, and initial/control focus is never forced from `InitializeComponent()`.
58. Static event subscriptions, including `Application.Idle`, are detached deterministically. An `Any()` gate before dialog population is permitted for a repeatable source. One-shot inputs keep one-pass or snapshot semantics. The UI thread owns control state.
59. Every dialog-box `Button` uses `87 x 26` pixels unless a documented product constraint requires otherwise. Sizing changes preserve deliberate alignment.
60. Interface members are implemented through ordinary public members; no explicit interface implementation such as `IInterface.Member` is introduced.
61. Defaults-only/read-only implementations that intentionally ignore harmless assignments use documented public no-op setters rather than throwing `NotImplementedException`, `NotSupportedException`, or another exception merely to enforce that policy.
62. A no-op setter is used only when silently discarding the assignment is the documented, harmless contract; when the caller must observe a failed state change, the abstraction communicates that failure explicitly instead.

### Algorithm ownership and regression checks

63. Each recovery boundary catches the highest applicable exception type in a shared inheritance chain. Separate catches for unrelated types serve different recovery contracts.
64. Every shared algorithm has one authoritative owner. The second use calls it. The search includes inline equivalents, direct bypasses and recovery paths across the solution.
65. Common behavior is centralized. Genuine variations are isolated. Enum selection, factory mapping, execution and output checks are each in the appropriate place.
66. Shared mutable state has an explicit lifetime and synchronization policy. Request, batch and item state remain isolated.
67. Tests verify each workflow's completion rule and the operations that must never run after an early stop, exhaustion, cancellation or terminal failure.
68. Reference arguments, value domains and required object state are checked at each boundary. Conditional access and coalescing express meaningful optional behavior.
69. Explicit `finally` blocks call reusable, independently safe cleanup operations in order. Ownership transfer prevents double release.
70. Diagnostic writers own enablement. Silent calls stay quiet during acquisition, work, recovery and cleanup. Tests verify which boundary handles acquisition failure.
71. Concurrency preserves priority, required effects and resource lifetime. Iteration and materialization occur at the intended time.
72. Regression tests cover the owner and its callers. The follow-up search accounts for remaining copies, obsolete dependencies and prior findings.
73. Affected documentation reflects the current implementation, and diagram keys precede readable, verified diagrams.
74. Builders begin with the first meaningful input and return the finished object from the final semantic operation. Only a genuinely trivial parameterless framework or builder construction uses the `FromScratch()` exception.

## Revision history

The revision sequence omits the capital letter **I** by convention. H is followed by J. Revisions continue from Z to AA and AB. Changes made on the same date appear in revision order.

For the next edition, start from the latest complete text, confirm the predecessor in the header and append one dated entry. Verify that the revision and date agree across the header, the history and any archival filename.

### July 2026

| Revision | Date | Principal change |
| --- | --- | --- |
| A | 4 July | Established SOLID, DRY and Clean Code principles, illustrated with payroll services. |
| B | 4 July | Named the manifesto and expanded Dependency Eversion, fluent programming and functional programming. |
| C | 4 July | Adopted Markdown. Added interface design, file/class/member responsibilities, MVP, logging and configuration examples. |
| D | 4 July | Extended responsibility to modules and introduced the workflow families and narrow contracts. |
| E | 6 July | Clarified the opening SOLID heading and updated the document date. |
| F | 6 July | Specified how to write diagnostic messages that use a conditional expression. |
| G | 10 July | Defined when to extract helpers and ruled out wrappers whose only work is one log statement. |
| H | 17 July | Established direct property access and exceptions for changing or expensive values. |
| J | 18 July | Consolidated H with the operational C# rules and added the implementation manual and pre-commit checklist. |
| K | 18 July | Set the conditions for narrow, justified exceptions to the standards. |

### August 2026

| Revision | Date | Principal change |
| --- | --- | --- |
| L | 16 August | Standardized workflow order arrays, orchestration XML documentation and diagnostic boundaries. |
| M | 16 August | Paired logged and silent validation, with the same decisions and silence throughout the call path. |
| N | 16 August | Expanded developer-facing contract documentation, assembly metadata conventions and separate scaffold and implementation commits. |
| O | 28 August | Clarified collection guards, validation loops, validator references, Live Templates, PostSharp tracing and synchronization review. |

### September 2026

| Revision | Date | Principal change |
| --- | --- | --- |
| P | 1 September | Defined validator events, corrective messages, focus recovery and respect for the Windows font picker. |
| Q | 3 September | Made the latest maintainer-authored source authoritative and standardized Vista-style folder selection. |
| R | 4 September | Made `result` control ordinary returns and defined provisional values around gates. |
| S | 4 September | Required one applicable catch per exception inheritance chain and focused extraction for nested recovery. |
| T | 6 September | Defined responsibility decomposition, workflow selection and construction order, stage-aware contexts, native boundaries, UI thread ownership and temporary diagnostic amplification. |
| U | 6 September | Recorded the use of the literal copyright symbol © in source text. |
| V | 9 September | Directed that illustrative code omit license headers. The rule for actual repository headers remains in force. |
| W | 15 September | Required the three-file Windows Form family, Visual Studio project nesting and standard Form icon. |
| X | 17 September | Defined dialog contracts, control names, modal results, close validation, focus, event lifetime and sequence handling. |
| Y | 17 September | Refined X. Retained useful `Any()` checks for repeatable inputs, standardized 87 × 26 dialog buttons and hid the dialog icon while retaining the Form resource. |
| Z | 22 September | Established semantic factory entry points, staged framework builders, meaningful terminal methods and a narrow exception for trivial `FromScratch()` construction. |
| AA | 26 September | Required ordinary public implementations of interface members. Allowed documented no-op setters when discarding an assignment is harmless and consistent with the contract. |

### December 2026

| Revision | Date | Principal change |
| --- | --- | --- |
| AB | 23 December | Extended AA with per-algorithm ownership, enum-selected strategies, service and context lifetimes, deterministic composition, safe cleanup, empty collection results, centralized diagnostics and solution-wide verification. |

### Edition notes

The dates for H and V follow their archived filenames. Their internal date fields carried forward 10 July and 6 September, respectively.

The original T is the 6 September revision. The December working copy carried the same internal letter and incorporated additions to S. AB integrates those additions into AA and retains the intervening revisions. The examples now follow V's header rule, and the copyright symbol and punctuation have been restored from the earlier text.

[Return to Revision AB](#revision-ab-scope) · [Pre-commit checklist](#pre-commit-engineering-checklist)