# 52. Name a Plain Old Java Object and Invoke It by Name

*Originally published on LinkedIn: <https://lnkd.in/p/gK5AnEpM>*

Post 51 defined *programming-by-name* as a composition layer across the CPU, LLM, and brain stacks, and promised to show how each stack stands behind a name. Before dropping into code, it helps to state the paradigm at its top level of abstraction—and then examine what it takes for an ordinary programming language to align with it.

This post moves in three steps. Section 1 summarizes the theory of programming-by-name and reduces its runtime use to one line of pseudocode. Section 2 walks through the key mechanisms in Java that implement that abstraction on top of a plain old Java object. Section 3 looks ahead to the next post: simulating the traditional synchronous invocation that Java programmers expect.

## 1. Programming-by-name at the top level of abstraction

### 1.1 Active intelligent entities across three stacks

Programming-by-name starts by treating code, AI, and people as the same kind of composition unit—*intelligent entities* (Post 46)—operating at three distinct grades of intelligence:

1. **CPU stack (deterministic intelligence):** objects and services executing specified rules at machine speed.
2. **LLM stack (artificial intelligence):** AI agents interpreting meaning in context and bridging ambiguity.
3. **Brain stack (natural intelligence):** people and organizations bringing human judgment, commitment, and accountability.

Across all three stacks, every intelligent entity is considered *active*. A person thinks and acts independently; an agent runs inside its own harness; at the composition boundary, no entity sits inert waiting to borrow a caller's execution thread. When a message arrives, the entity acts on its own. Where an underlying construct is passive—as an ordinary object in memory is—it is the local implementation's job to activate it.

### 1.2 Qualified names, mediated delivery, and addresses

To compose these entities without coupling to what sits inside them, programming-by-name represents each entity and what it can do with a qualified name: **name#ability**. Both an entity's name and its ability may contain dots—for example, in hierarchical module names or domain-style identifiers—so **#** separates the entity from the ability rather than a dot.

Programming-by-name does not allow direct access among entities. No participant holds a raw reference or direct handle to another. Instead, all interaction goes through a mediating carrier service, called **LePost** in my *Lemina Addressing Metamodel* [1].

Mediated services route by *addresses* rather than *names*, because names and addresses serve two very different scales (Post 51). Names serve human and LLM mental models (Post 49). Whether you are building a small feature or a large workflow, composing the involved participants takes tens or perhaps hundreds of names—never millions. Addresses serve mediated delivery services that must be able to reach millions, billions, or trillions of intelligent entities across runtimes and networks. Think of internet domains: in your own work you rely on a small, familiar handful of them, while the internet as a whole holds hundreds of millions.

Inside a full **LePost** implementation, **name#ability** maps to **address#attention**: **name** maps to **address** (locating the target recipient position), and **ability** maps to **attention** (selecting what the delivered message invokes at that position) [1].

### 1.3 Composing established entities with one-way messages

Once the participating entities are established, writing a program means composing the involved entities—by *names* (**name#ability**) at design time, and by *addresses* (**address#attention**) at runtime or delivery time.

In the programming-by-name paradigm itself, there is only one interaction act: *one-way asynchronous messaging* (Posts 47, 51). The sender hands a message to the mediating service and moves on; the recipient owes no reply. Written in Java-style pseudocode, the top-level abstraction is a single line:

**lePost.send("\<name\>#\<ability\>", msg)**

Here **msg** is the abstract message passed to the target ability. At the paradigm surface, **send** always uses **name#ability**. Inside a full **LePost** implementation, static or dynamic bindings between names and addresses translate **name#ability** into **address#attention** for delivery. Section 2's Java proof of concept is too simple to need a separate name-to-address binding layer, so its code works directly with **name#ability** throughout.

**Programming-by-name models code, AI, and people as active intelligent entities reached only through mediated one-way messages: people and LLMs compose with bounded sets of names (name#ability), carriers deliver to scalable addresses (address#attention), and using an established entity reduces to lePost.send("\<name\>#\<ability\>", msg).**

## 2. Java mechanisms for programming-by-name

Here is what that one-line abstraction looks like at a concrete Java call site:

```java
// lePost is the carrier that mediates between senders and named objects.
lePost.send("adder#add", 2, 3);
System.out.println("send returned on the main thread");

// Output:
// send returned on the main thread
// 2 + 3 = 5 on the carrier thread
```

The call site holds no reference to an **Adder**. It uses only **lePost** and the string **"adder#add"**, passing **2** and **3** as the message. **send** returns immediately on the **main** thread, while the addition runs on a different thread named *carrier*—the two output lines can even appear in the opposite order, because nothing makes the calling thread wait for the sum. By *invoke*, I mean what Post 46 meant: posting a one-way message to a name and moving on. Java also has a narrower **invoke**, **Method.invoke**, which **LePost** uses underneath to make the actual method call.

Java was built around typed references and synchronous calls on passive objects, yet plain Java already has every mechanism needed to line up with programming-by-name. The snippets below come from a minimal, happy-path proof of concept of **LePost** [1]. Rather than listing a full program, the five subsections isolate each mechanism that bridges Java to Section 1's abstraction.

### 2.1 Plain old Java objects stay untouched

Here is **Adder**, the deterministic entity behind **"adder"**:

```java
public class Adder {
    public int add(int a, int b) {
        int sum = a + b;
        System.out.println(a + " + " + b + " = " + sum + " on the carrier thread");
        return sum;
    }
}
```

The print statement is there only to show which thread runs **add**. Without it, **Adder** is as plain as Java gets: no base class, no interface, no annotation, and no import from Lemina. It does not know **LePost** exists. In an enterprise system, a name like **Billing** normally stands above a coarser module built from dozens of objects (Post 51); **Adder** stands in for such a module here because it is small enough to inspect whole.

**To participate in programming-by-name, a plain Java object needs nothing new inside its class. Everything that makes it reachable and active lives outside it.**

### 2.2 A concurrent map binds the name and isolates the reference

Before any code can send to **adder**, startup wires the carrier and registers the object once:

```java
LePost lePost = new LePost();
lePost.register("adder", new Adder());
```

Inside **LePost**, registered objects live in a thread-safe map:

```java
private Map<String, Object> objects = new ConcurrentHashMap<>();

public void register(String name, Object object) {
    objects.put(name, object);
}
```

That map performs two jobs at once. First, without a separate name-to-address binding layer in this proof of concept, the map binds the entity name **"adder"** directly to the object behind it. Second, because **new Adder()** is created inside the **register** call and handed straight into **LePost**, outside code keeps no JVM reference to it. The map holds the only reference, enforcing Section 1's rule against direct access. (It uses **ConcurrentHashMap** because a name may be registered on one thread and looked up on another.)

Compare the usual Java style: **Adder adder = new Adder();** hands the caller a JVM reference, and **adder.add(2, 3)** invokes it directly. A JVM reference means something only inside one running program. A text name like **"adder"** can be written in a configuration file, sent over a network, or shown to an LLM that chooses collaborators by what their names mean (Post 49).

**A concurrent map binds a text name to the sole object reference, cutting off direct JVM access so callers can reach the object only through LePost.**

### 2.3 Textual send parses name#ability and packs msg as arguments

At the call site, the sender wrote **lePost.send("adder#add", 2, 3)**. Inside **LePost**, **send** bridges Section 1's abstract **lePost.send("\<name\>#\<ability\>", msg)** to Java:

```java
public void send(String qualifiedName, Object... args) {
    String name = qualifiedName.split("#")[0];
    String ability = qualifiedName.split("#")[1];

    Object object = objects.get(name);
    Method method = findMethod(object, ability);

    executor.execute(() -> activate(object, method, args));
}
```

Two Java mechanisms carry the abstraction here. First, string parsing splits the qualified name **"adder#add"** at **#** into **"adder"** (the entity *name*, which finds the registered object) and **"add"** (the *ability*, which for a Java object is the target method name). Second, Java represents the abstract **msg** idiomatically for method calls as variadic **Object... args**, letting one uniform **send** signature accept whatever arguments the target ability expects.

Because **qualifiedName** is plain text and the payload travels as **Object...**, the Java compiler does not look inside the quotes or check parameter types at the call site, and whatever **add** returns is ignored because a one-way send has no return path. Rename **add** in an IDE, and **"adder#add"** may not follow. Post 23 called this a check moving off the compiler and onto tests—a real trade that Section 2.5 contrasts with an older strongly typed design.

**Text splitting on # and variadic Object... arguments give Java a uniform one-way send surface, trading compile-time call checking for mediated decoupling.**

### 2.4 Reflection turns ability into a Method at runtime

Once **send** extracts the ability string **"add"**, Java reflection resolves it to a callable method on the target object at runtime:

```java
private Method findMethod(Object object, String ability) {
    return Arrays.stream(object.getClass().getMethods())
            .filter(method -> method.getName().equals(ability))
            .findFirst().orElseThrow();
}
```

**getMethods()** lists the public methods of **Adder**'s class, including inherited ones, and selects the match named **add**. That runtime lookup is why **Adder** needed no special interface or adapter in Section 2.1: reflection finds **add** exactly as **Adder** already wrote it.

Autoboxing and unboxing quietly bridge the argument types. Because **send** accepts **Object...**, the literals **2** and **3** travel as **Integer** objects; when the carrier invokes **add**, **Method.invoke** unwraps them back to primitive **int** parameters. (Method overloading is out of scope in this proof of concept: if two public methods shared a name, **findMethod** would simply pick the first one encountered.)

**Reflection resolves the textual ability to a Java Method at runtime, allowing plain objects to expose their abilities without implementing framework interfaces.**

### 2.5 A carrier thread activates a passive Java object

Section 1 stated that every intelligent entity is active. An ordinary Java object is *passive*: it sits inert in memory, and in a standard Java call (**adder.add(2, 3)**), the caller hands over its own thread to run the method (Post 23, Post 51). Putting a Java object behind a name does not make it active by itself. The local Java implementation has to *activate* it—giving it independent execution so it behaves like an active intelligent entity.

In **LePost**, a single-thread executor and **Method.invoke** perform that activation:

```java
private ExecutorService executor =
        Executors.newSingleThreadExecutor(task -> new Thread(task, "carrier"));

private void activate(Object object, Method method, Object[] args) {
    try {
        method.invoke(object, args);
    } catch (Exception e) {
        e.printStackTrace();   // a one-way send has no one to tell
    }
}
```

When **send** calls **executor.execute(() -> activate(object, method, args))**, it places a task on the executor's queue and returns immediately on the sender's thread. The executor's *carrier* thread takes tasks off that queue and invokes each method independently of the caller, turning a passive Java object inside **LePost** into an active entity. This proof of concept uses **newSingleThreadExecutor** strictly to keep the discussion simple; Lemina leaves concurrency policy open to each carrier [1], so a more advanced implementation can choose more sophisticated concurrent designs—such as dedicated virtual threads per entity (Post 23) or custom schedulers—without changing **lePost.send**.

The activation shape itself has classic roots. In 1996, R. Greg Lavender and Douglas C. Schmidt documented the Active Object pattern, which "decouples method execution from method invocation" for an object "that resides in its own thread of control," contrasting it with passive objects that "execute their methods in the thread of control of the client that invoked the methods" [2]. Where Active Object reaches the target through a strongly typed Proxy and dedicated Method Request classes per operation [2], **LePost** makes the opposite trade: it passes loosely typed textual messages, writes zero per-class boilerplate, and accepts the runtime check noted in Section 2.3.

Because these snippets follow the happy path only, a misspelled name or ability throws an exception, a failing method only prints a stack trace, and carrier shutdown is omitted.

**An executor thread activates passive Java objects so they operate as active intelligent entities—decoupling execution from the sender's thread while leaving richer concurrency designs to the carrier implementation.**

## 3. Next: the synchronous invocation Java programmers expect

Back at the call site in Section 2, **Adder** computed **5**, and nothing received it. That fits the programming-by-name paradigm, where one-way asynchronous messaging is the only interaction act and a send carries no return path.

In a Java programmer's mental model, though, invoking a method normally waits and brings the result back:

**int sum = adder.add(2, 3);**

Synchronous calls are not part of the programming-by-name paradigm itself, yet a local Java implementation can simulate one on top of it by pairing two one-way asynchronous messages in opposite directions with a wait in between:

**int sum = lePost.call("adder#add", 2, 3);**

The next post shows how to implement that synchronous invocation by name in Java—and the rule that comes with waiting when objects run on a carrier thread.

**A plain Java object joins programming-by-name through reference isolation, qualified-name parsing, reflection, and carrier-thread activation; the next post simulates the synchronous call Java programmers expect out of two one-way messages.**

---

## References

[1] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies textual addressing, one-way mediated delivery through a carrier (LePost), separation of address, position, and registered backing entity, and open carrier delivery/activation policy.

[2] R. Greg Lavender and Douglas C. Schmidt, "Active Object: An Object Behavioral Pattern for Concurrent Programming." <https://www.dre.vanderbilt.edu/~schmidt/PDF/Act-Obj.pdf>. Revised version of a chapter in *Pattern Languages of Program Design 2*, edited by John Vlissides, Jim Coplien, and Norm Kerth, Addison-Wesley, 1996. Describes a Proxy, Method Requests, an Activation Queue, a Scheduler that runs in the Servant's thread, and Futures for results, and contrasts active objects with passive objects that run in the client's thread.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 51: *Defining Programming-by-Name: A Composition Layer for Code, AI, and People* <https://lnkd.in/p/gf4hkZXp>
- Post 49: *Why Code and AI Can Be Unified by Name* <https://lnkd.in/p/gZ229GUw>
- Post 47: *Three Prerequisites Before Objects, Agents, and People Can Work Together* <https://lnkd.in/p/gbJCzccY>
- Post 46: *Deterministic Programming Composes Objects. Semantic Programming Composes Intelligent Entities.* <https://lnkd.in/p/gxju-Ni3>
- Post 23: *Take the Races Out of Your Java Objects, and Out of Your Head* <https://lnkd.in/p/gQsHBWEq>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
