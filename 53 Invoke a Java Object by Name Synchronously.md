# 53. Invoke a Java Object by Name Synchronously

*Originally published on LinkedIn: <https://lnkd.in/p/ghEPXxZx>*

Post 52 showed how a plain old Java object joins *programming-by-name* through **LePost**: **lePost.send("adder#add", 2, 3)** queued the addition on a carrier thread and returned immediately on **main**. **Adder** computed **5**, and nothing received it—because in programming-by-name, one-way asynchronous messaging is the only shared act.

Java programmers, however, expect an invocation to wait and bring a value back. The thesis of this post is simple: synchronous invocation is something Java can offer its callers locally, while across the CPU, LLM, and brain stacks, the shared interaction remains one-way messaging. Here, *synchronous* describes the call from the caller's point of view: **int sum = lePost.call("adder#add", 2, 3);** waits and returns **5**, even though two one-way asynchronous messages do the work underneath.

Section 1 extends Post 52's minimal **LePost** proof of concept to build **call** and examine the waiting rule that comes with carrier threads. Section 2 steps back to the theory and design choices behind it.

## 1. Simulating synchronous invocation by name in Java

At the call site, invoking by name now feels like an ordinary Java call, while the caller still holds no reference to **Adder**:

```java
// lePost mediates the call; the caller still holds no reference to Adder.
int sum = lePost.call("adder#add", 2, 3);
System.out.println("2 + 3 = " + sum + " on the main thread");

// Output (always in this order):
// 2 + 3 = 5 on the carrier thread
// 2 + 3 = 5 on the main thread
```

**Adder** stays exactly as Post 52 left it—including its print line—with no base class, no interface, no annotation, and no awareness of **LePost**. Notice the output order: in Post 52, the two lines could appear in either order because **main** moved on immediately. Now **main** waits for the reply, so the carrier-thread line always prints first.

The five subsections below extend Post 52's happy-path **LePost** one mechanism at a time, rather than listing a complete program.

### 1.1 Carrying replyTo on the envelope

In Post 52, **send** carried only a target **qualifiedName** and **args**. To let a one-way message request a reply without touching **Adder**'s method signature, **LePost** adds **sendWithReplyTo**, carrying an optional **replyTo** name alongside the target:

```java
public void send(String qualifiedName, Object... args) {
    sendWithReplyTo(qualifiedName, null, args);
}

public void sendWithReplyTo(String qualifiedName, String replyTo, Object... args) {
    String name = qualifiedName.split("#")[0];
    String ability = qualifiedName.split("#")[1];

    Object object = objects.get(name);
    Method method = findMethod(object, ability);

    executor.execute(() -> activate(object, method, replyTo, args));
}
```

Post 52's **send** now delegates to **sendWithReplyTo** with a **null** return address. Because **replyTo** travels **on the envelope**—handled by **LePost** outside **args**—**Adder.add(int a, int b)** still receives only **2** and **3**.

### 1.2 Turning a method's return value into a second one-way message

In Post 52, **activate** ran **method.invoke(object, args)** and discarded what **add** returned. Now **activate** captures the return value (or thrown exception) and, when **replyTo** is present, posts it back as a second one-way message:

```java
private void activate(Object object, Method method, String replyTo, Object[] args) {
    Object result;
    try {
        result = method.invoke(object, args);
    } catch (Exception e) {
        result = e;
    }
    if (replyTo != null) {
        send(replyTo, result);
    }
}
```

When a carrier thread runs **Adder.add(2, 3)**, **result** holds **5** (boxed as **Integer**). **LePost** then calls **send(replyTo, result)**—a second one-way message in the opposite direction, with no **replyTo** of its own so the exchange stops there. **Adder** never knows a reply was sent for it.

### 1.3 A one-shot reply object bridges the reply back to the caller

The second one-way message needs a named destination that wakes the waiting thread with the result. Why mint a fresh temporary name for every call? If ten calls are outstanding at once, each temporary reply name ensures the right answer wakes the right caller.

Java's **CompletableFuture** handles the waiting and waking; registering a one-shot **ReplyToFuture** under a fresh name brings it into **LePost**:

```java
public static class ReplyToFuture<T> extends CompletableFuture<T> {
    private final LePost lePost;
    private final String name;

    ReplyToFuture(LePost lePost, String name) {
        this.lePost = lePost;
        this.name = name;
    }

    public void onResult(Object result) {
        lePost.unregister(name);
        if (result instanceof Throwable error) {
            completeExceptionally(error);
        } else {
            complete((T) result);
        }
    }
}
```

Alongside Post 52's **register**, **LePost** adds **public void unregister(String name) { objects.remove(name); }**. Because **ReplyToFuture** is registered just like any other plain object, the reply travels through the exact same **send** and reflection path—landing on **onResult**, which removes the temporary name so it does not leak and completes the future with the result (or failure).

### 1.4 Pairing two one-way messages with a wait to build call

With **sendWithReplyTo**, reply forwarding in **activate**, and **ReplyToFuture** in place, **call** takes just a few lines:

```java
public <T> T call(String qualifiedName, Object... args) {
    String replyName = UUID.randomUUID().toString();
    ReplyToFuture<T> future = new ReplyToFuture<>(this, replyName);
    register(replyName, future);

    sendWithReplyTo(qualifiedName, replyName + "#onResult", args);

    return future.join();
}
```

Registering **future** right after construction keeps its lifecycle visible in **call** and avoids publishing the object before its constructor finishes. **future.join()** blocks until the reply arrives (like **get()**, without checked exceptions, wrapping failures in an unchecked **CompletionException**).

Trace **int sum = lePost.call("adder#add", 2, 3);** across both directions:

1. **main** creates a fresh **UUID** name—say, **9b1d-4c2a** (shortened for readability)—and registers a **ReplyToFuture** under it.
2. **main** sends **Message 1**—**sendWithReplyTo("adder#add", "9b1d-4c2a#onResult", 2, 3)**—and blocks on **future.join()**.
3. A carrier thread invokes **Adder.add(2, 3)**, prints the carrier-thread line, gets **5**, and sends **Message 2**—**send("9b1d-4c2a#onResult", 5)**.
4. A carrier thread invokes **onResult(5)** on **9b1d-4c2a**, unregisters **9b1d-4c2a**, and calls **complete(5)**.
5. **future.join()** unblocks on **main** and returns **5**, which Java unboxes to **int**.

As a happy-path proof of concept, this snippet treats any returned **Throwable** as a failure and omits timeouts, cancellation, unwrapping reflection's **InvocationTargetException**, and cleanup if delivery fails (the same **ReplyToFuture** pattern also readily supports a non-blocking **futureCall** returning **Future\<T\>**).

**Two one-way messages carry the request and reply. Java's CompletableFuture supplies the local wait that makes the invocation synchronous for the caller.**

### 1.5 Moving to a thread pool—and the carrier-thread deadlock rule

Post 52 ran **LePost** on a single carrier thread (**Executors.newSingleThreadExecutor**). That works for **lePost.call("adder#add", 2, 3)** only when the call comes from an *outside* thread such as **main**, leaving the single carrier thread free to deliver both messages.

Now imagine a second registered object—say, **Calculator**—whose method runs *on* that single carrier thread and calls **lePost.call("adder#add", 2, 3)**. The program deadlocks immediately. **Calculator** occupies the only carrier thread and waits for the answer. Meanwhile, **adder#add** sits in the queue waiting for that same thread. The addition never runs, so the reply is never even created.

To allow nested calls across named objects, Post 53 replaces Post 52's single-thread executor with a cached thread pool (whose thread count grows on demand without a fixed cap):

**private ExecutorService executor = Executors.newCachedThreadPool();**

Now, when **Calculator** blocks on **future.join()**, other pool threads can run **adder#add** and deliver **onResult**, unblocking **Calculator**. **Adder** is stateless, so two carrier threads can safely invoke it at once; a stateful object updating a shared field (like Post 23's **Tally**) would require a different execution policy (such as per-object serialization, Post 23).

Switching to a thread pool does not make waiting free. In production, a carrier still has to manage several familiar engineering concerns:

- **Fixed pools can still deadlock by starvation.**
- **Cached pools grow threads effectively without bound and trade away single-thread isolation** (Post 23).
- **Per-object single threads can still deadlock on mutual call cycles.**
- **The waiting rule:** do not block a carrier thread on a reply that needs that same thread (or an exhausted pool) to run; use **sendWithReplyTo** instead.

**Switching the carrier to a thread pool lets nested synchronous calls complete, while moving the cost of waiting into carrier-level engineering concerns.**

## 2. The theory and design choices behind call

Section 1 built **lePost.call("adder#add", 2, 3)** from a temporary reply object, a return address, and a wait. That shape is not a Java hack—it reflects how programming styles record what happens next, and two deliberate design choices about interoperability and legacy code.

### 2.1 Three familiar ways to represent what happens next

When one participant asks another to do something, there are three familiar (and overlapping) ways across programming styles to represent **what happens next**—the **continuation**:

1. **Synchronous calls (procedural and object-oriented):** The caller runs **int sum = adder.add(2, 3);** and waits on the same thread. What happens next lives implicitly on the call stack, which resumes when the method returns.
2. **Callback functions (functional and async style):** The caller passes a function or closure representing the next step, such as **add(2, 3, sum -> ...)**. What happens next becomes an explicit function in memory.
3. **Return addresses (messaging and actors):** The caller sends a one-way asynchronous message carrying a **return address**. Any reply arrives as a separate message sent to that address.

This third style has well-established roots. In 1977, Carl Hewitt showed how familiar sequential control structures could be expressed through one-way message passing, with a **continuation actor** designated to receive the result [1]. Two years earlier, Gerald Sussman and Guy Steele found that actors and lambda expressions could share the same implementation in their experimental Scheme interpreter—for sequential control, a closure can express the continuation that receives a result [2]. Enterprise messaging later cataloged the same exchange as the **Request-Reply** and **Return Address** patterns, placing a return address in the message header so a receiver knows where to send its reply [4].

Look back at Section 1 with that lens: **9b1d-4c2a#onResult** tells **LePost** where to deliver the answer, and completing the future lets the waiting Java caller continue from where it stopped. More broadly, a return address identifies *where* the answer goes, while the behavior behind that address determines *what happens next*—the same separation that underlies naming in Post 51.

### 2.2 Why programming-by-name uses return addresses

Programming-by-name commits to one-way messaging—with optional return addresses entering whenever a reply is desired—because it composes *active* entities across the CPU, LLM, and brain stacks (Posts 51, 52), operating across microseconds, seconds, and hours, or never replying at all (Post 47).

Threads *can* wait for remote work, and some runtimes *can* serialize closures across machines. Neither, however, spans all three stacks cleanly: a Java call stack belongs to a JVM thread, and a serialized closure still assumes a compatible code runtime—not an AI agent harness or a person's device (Post 47).

Textual return addresses require no shared execution environment across the three stacks. At the composition surface, callers work with a qualified reply name such as **9b1d-4c2a#onResult**; inside a full **LePost** implementation, name bindings resolve it to an underlying Lemina address for mediated delivery (Post 52) [3]. Deterministic code, an AI agent, and a person can all hold a return address and send a separate reply back to it.

### 2.3 Local calling styles and interoperability

One-way messaging with return addresses is already enough to express request-reply, yet forcing every Java programmer to write manual **sendWithReplyTo** pairs disrupts a stable mental model they have relied on for decades.

Separating **the shared boundary** from **the local calling style** solves that tension. Because higher-level call styles can be implemented locally using one-way messages and return addresses, each host language can meet its programmers on familiar ground:

- **Java or other OOP languages** can offer a synchronous **call** (two one-way messages with a local wait).
- **JavaScript, Python, or C#** can offer a **Promise** or **async-await** over the same two messages.
- **Functional code** can attach a callback to a temporary reply name.
- **Actor languages like Erlang** can stay directly with one-way **send** and an explicit return address.

Different languages can offer different local calling styles while remaining interoperable, provided their implementations agree on addressing, message formats, and the return-address convention. Behind **adder#add**, **Adder** never knows whether the sender blocked a Java thread, awaited a JavaScript promise, or walked away after posting a one-way message.

Keeping **call** as a local Java offering also keeps its limits plain. Blocking fits fast, local CPU objects like **Adder**. When calling a slow remote service, an AI agent, or a person, the caller can send a one-way request and arrange to receive the answer later, without parking a thread.

That leaves one detail the two sides must still agree on: where does the return address travel, and who is responsible for sending the reply?

### 2.4 Who sends the reply—LePost or the recipient?

Under the *Lemina Addressing Metamodel*, every message consists of a delivery-facing **envelope** and an **optional, opaque payload** (Post 51) [3]. Its specification explicitly distinguishes two places **replyTo** can travel, answering who sends the reply [3]:

1. **On the envelope (LePost sends the reply—for pre-existing, unaware code):** This is what Section 1 did. When a child model places **replyTo** on the envelope, it becomes a shared commitment for conforming bindings [3]. Automatically forwarding a Java method's return value upon completion is then a choice made by this Java binding: a plain object like **Adder** stays untouched, **Adder.add(2, 3)** returns **5**, and **LePost** forwards **5** to **replyTo** for it.
2. **In the payload (the recipient sends the reply—for aware entities):** A payload **replyTo** convention remains local unless another model standardizes it [3], keeping **LePost** blind to the payload while giving the recipient full control over how and when to reply.

That second option matters whenever a method's return value is *not* the final reply. Automatic carrier forwarding on method return works for a plain synchronous object like **Adder** because **5** is ready the moment **add** exits. It does not fit a **void** method, an asynchronous program that delegates to another named entity before answering, or a program that wants to forward **replyTo** so a downstream entity sends the answer straight back to the original caller. When **replyTo** travels in the payload, the recipient decides when and how the reply is sent.

**Synchronous invocation is something Java can offer its callers locally, while across the three stacks the shared interaction remains one-way messaging. Putting replyTo on the envelope lets untouched Java objects reply automatically through LePost; putting it in the payload lets aware programs, agents, and people control when and how the reply is sent.**

---

Posts 52 and 53 complete the Java walkthrough for the CPU stack: naming and activating a plain object for one-way messaging, then restoring Java's synchronous call experience locally on top of it. From here, we can either explore how to implement programming-by-name in other languages such as Python, JavaScript, or Erlang, or move straight behind the door of the second stack—putting an LLM or AI agent behind a name.

---

## References

[1] Carl E. Hewitt, "Viewing Control Structures as Patterns of Passing Messages," *Artificial Intelligence* 8(3): 323–364, June 1977 (<https://doi.org/10.1016/0004-3702(77)90033-9>); originally MIT AI Memo 410, December 1976 (<https://dspace.mit.edu/handle/1721.1/6272>, pp. 13–14). Shows how familiar sequential control structures can be expressed as patterns of message passing, designating a *continuation actor* in a request envelope to receive the result.

[2] Gerald Jay Sussman and Guy Lewis Steele Jr., *Scheme: An Interpreter for Extended Lambda Calculus*, MIT AI Memo 349, December 1975. <https://hdl.handle.net/1721.1/5794>. Investigates Hewitt's Actor model in an experimental Scheme interpreter, showing how actors and lambda expressions can share an implementation and how closures express continuations for sequential control.

[3] Rex Young, *Lemina Addressing Metamodel*, Zenodo, June 18, 2026. <https://doi.org/10.5281/zenodo.20680627>. Specifies one-way mediated delivery through **LePost**, the separation between a delivery-facing envelope and an optional, opaque payload, and (§9) the distinction between an envelope-level reply-to commitment and a payload-level reply-to convention.

[4] Gregor Hohpe and Bobby Woolf, *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*, Addison-Wesley, 2003. <https://www.enterpriseintegrationpatterns.com/patterns/messaging/ReturnAddress.html>. Documents the Request-Reply and Return Address patterns, placing a return address in the message header so a receiver knows where to send its reply over one-way message channels.

## Earlier in this series

All posts are archived in the GitHub repository: <https://github.com/young-rex/3-processors-cpu-llm-brain>

- Post 52: *Name a Plain Old Java Object and Invoke It by Name* <https://lnkd.in/p/gK5AnEpM>
- Post 51: *Defining Programming-by-Name: A Composition Layer for Code, AI, and People* <https://lnkd.in/p/gf4hkZXp>
- Post 49: *Why Code and AI Can Be Unified by Name* <https://lnkd.in/p/gZ229GUw>
- Post 47: *Three Prerequisites Before Objects, Agents, and People Can Work Together* <https://lnkd.in/p/gbJCzccY>
- Post 23: *Take the Races Out of Your Java Objects, and Out of Your Head* <https://lnkd.in/p/gQsHBWEq>
- Post 00: *This series has formed a vision.* <https://lnkd.in/p/gZR-S3KV>
