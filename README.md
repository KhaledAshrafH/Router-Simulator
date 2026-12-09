<div align="center">

<img src="assets/Router-Simulator-cover-rounded.png" alt="Router Simulator cover" width="100%" />

# Router Simulator

**Multithreaded Java simulation of a Wi-Fi router that caps simultaneous connections with a hand-written counting semaphore (synchronized + wait/notify), one thread per device, with a Swing front end.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/router-simulator"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Router-Simulator/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A router can serve only a limited number of Wi-Fi connections at once. **Router Simulator** models this classic *bounded resource* synchronization problem in Java: every device is its own **thread**, and a **counting semaphore**, written from scratch on top of Java monitors, lets at most *N* devices be online at the same time. When all *N* connections are taken, the next device blocks inside the semaphore and is woken up as soon as a connection is released.

You enter the number of connections and the devices in a small **Swing** window. The devices then arrive, connect, go online, log out and leave, concurrently, and the full event log is shown when the run ends.

## ✨ Highlights

- **Hand-written counting semaphore** ([`semaphore.java`](src/router/semaphore.java)), with no `java.util.concurrent`: `P()` and `V()` are `synchronized` methods that use `wait()` and `notify()` on the semaphore's own monitor.
- **One thread per device** ([`Device.java`](src/router/Device.java) extends `Thread`). All devices start together, and the semaphore alone decides who gets a connection and who waits.
- **Device lifecycle**: arrive → connect (`P`) → log in → online activity for 2 s → log out → release (`V`), with the release in a `finally` block so a connection is always returned.
- **Swing front end**: number of connections, number of devices, and one `name type` line per device (`pc`, `mobile` or `tablet`).
- **Event log**: every event is printed to the console and collected in `States.txt`, which the window shows as **States of Devices** when the run ends.

## 🧠 How It Works

### The semaphore

The semaphore value starts at *N*, the number of connections. A non-negative value is the number of free connections; a negative value −*k* means *k* devices are waiting.

```java
public synchronized void P() {   // connect
    Val--;
    if (Val < 0)
        wait();                  // no free connection: block until a V()
}

public synchronized void V() {   // disconnect
    Val++;
    if (Val <= 0)
        notify();                // someone is waiting: wake one device
}
```

<sub>Simplified from `semaphore.java` (exception handling omitted).</sub>

Because both methods hold the semaphore's monitor, the decrement and the decision to wait form one atomic step, and `wait()` releases the monitor while the device sleeps. A `V()` therefore always finds the waiting device and never loses its wake-up.

### A device's lifecycle

```mermaid
sequenceDiagram
    participant D as Device thread
    participant S as semaphore (N)
    D->>D: arrived / arrived and waiting
    D->>S: P()
    Note over S: Val--, wait() while no connection is free
    S-->>D: connection granted
    D->>D: Login, online activity (2 s)
    D->>D: Logged Out
    D->>S: V()
    Note over S: Val++, notify() one waiting device
```

## 🖥️ Example

Two connections and four devices. These are real screenshots of the Swing window and its log:

| Input | States of Devices |
|:-:|:-:|
| <img src="assets/gui-input.png" alt="Router Simulator input form" width="360" /> | <img src="assets/gui-states.png" alt="Router Simulator event log" width="360" /> |

The same run as text. Khaled and Mahmoud take both connections. Passant and Salma wait, and each one logs in only after a connection has been released:

```text
- (Khaled)(mobile) arrived
- Connection 1 : Khaled Occupied
- Connection 1 : Khaled Login
- Khaled Perform Online Activity
- (Mahmoud)(tablet) arrived
- Connection 2 : Mahmoud Occupied
- Connection 2 : Mahmoud Login
- Mahmoud Perform Online Activity
- (Passant)(pc) arrived and waiting
- Connection 1 : Passant Occupied
- (Salma)(pc) arrived and waiting
- Connection 2 : Salma Occupied
- Connection 1 : Khaled Logged Out
- Connection 1 : Passant Login
- Passant Perform Online Activity
- Connection 2 : Mahmoud Logged Out
- Connection 2 : Salma Login
- Salma Perform Online Activity
- Connection 1 : Passant Logged Out
- Connection 2 : Salma Logged Out
```

<sub>Thread scheduling is non-deterministic, so the order of events changes from run to run.</sub>

With *N* connections and *D* devices, the devices go online in ⌈*D* / *N*⌉ waves of about 2 s each.

## 🧪 Concurrency Checks

The semaphore and the simulation were stress-tested with a small headless driver. It makes the same calls as the **Submit** button and passes the devices a subclass of the semaphore that counts how many devices hold a connection at each moment:

| Test | Setup | Result |
|---|---|---|
| Semaphore alone | 64 threads × 2,000 `P()`/`V()` pairs, on `semaphore(1)` and on `semaphore(3)` | Never more than 1 (or 3) threads inside at once. The value returns to 1 (or 3), and no thread is left blocked. |
| Full simulation | 100 runs: 1 connection × 3 devices (10 runs), 2 × 4 (30), 3 × 7 (40) and 4 × 10 (20) | Never more than *N* devices online at once. Every thread finishes, and each run takes ⌈*D* / *N*⌉ × 2 s (6 s, 4 s, 6 s, 6 s). |

There is no deadlock: there is only one lock (the semaphore's monitor), every device calls `P()` once, and `V()` runs in a `finally` block.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 8 (javac.source 1.8) |
| **Concurrency** | One thread per device, Counting semaphore built on synchronized, wait() and notify() |
| **GUI** | Java Swing |
| **Build** | NetBeans (Ant) |

## 📁 Project Structure

```text
Router-Simulator
├── src/router/
│   ├── Network.java       # entry point and the Swing form (class myRouter)
│   ├── Router.java        # holds the devices and starts their threads
│   ├── Device.java        # Thread: arrive → P() → login → activity → logout → V()
│   ├── semaphore.java     # counting semaphore on synchronized / wait / notify
│   └── DevicesType.java   # pc | mobile | tablet (also PC | MOBILE | TABLET)
├── States.txt             # event log of the last run
├── build.xml, manifest.mf # NetBeans (Ant) build
└── nbproject/
```

## 🚀 Getting Started

**Prerequisites:** JDK 8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/Router-Simulator.git
cd Router-Simulator
javac -d out src/router/*.java
java -cp out router.Network
```

Or open the folder in NetBeans and run it (main class `router.Network`).

In the window, enter the number of connections and the number of devices, then one device per line in the form `name type`:

```text
Khaled mobile
Mahmoud tablet
Passant pc
Salma pc
```

Press **Submit**. The log appears when the simulation has finished, after about 2.1 s per device.

> [!NOTE]
> The type must be exactly `pc`, `mobile` or `tablet` (or the upper-case forms), and the device list needs at least as many lines as the number of devices. Otherwise nothing happens when you press **Submit**, and the error is printed to the console.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Ebrahim Muhammed | [@EbrahimHeggy](https://github.com/EbrahimHeggy) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
