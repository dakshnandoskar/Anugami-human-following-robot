<div align="center">

# 🤖 Anugami

**अनुगामी** · *anugāmī* · Sanskrit for **"one who follows"**

### A four-wheeled Arduino robot that sees you and rolls after you.

🏆 **1st Rank, Electronic Mela 2.0**

*The follow-me idea behind a self-driving trolley bag, built small.*

![Arduino Uno](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Motor driver](https://img.shields.io/badge/Driver-L293D-E34F26?style=for-the-badge)
![Sensors](https://img.shields.io/badge/Sensors-Ultrasonic_+_2×_IR-6C3BF5?style=for-the-badge)
![Version](https://img.shields.io/badge/Hardware-Mark_3-FFC400?style=for-the-badge)

<img src="images/mark-3.jpg" alt="Anugami Mark 3 on its metal base" width="420">

**[How it works](#-how-it-works)** ·
**[Be the robot](#-be-the-robot)** ·
**[Evolution](#-evolution)** ·
**[Build it](#-build-it-yourself)** ·
**[Troubleshooting](#-troubleshooting)** ·
**[Credits](#-credits)**

</div>

---

> **Why "Anugami"?** The Sanskrit word joins *anu* (after) and *gāmī* (one who goes): someone who goes after you. That is this robot's whole job.

## ⚡ At a glance

| 👀 Sees with | 🧠 Thinks with | 🛞 Moves with | 🔋 Runs on |
|:---:|:---:|:---:|:---:|
| 1 ultrasonic sensor and 2 infrared sensors | Arduino Uno | 4 TT gear motors through an L293D shield | 9V batteries |

## 🧩 How it works

```mermaid
flowchart LR
    U["📡 Ultrasonic<br/>how far?"] --> A
    R["🔴 Right IR"] --> A
    L["🔴 Left IR"] --> A
    A["🧠 Arduino Uno"] --> D["⚙️ L293D shield"]
    D --> M["🛞 4 gear motors"]
    M -. "robot moves, sensors read again" .-> A
```

Each pass of the loop waits 50 ms, reads the sensors, and takes the first rule that matches:

```mermaid
flowchart TD
    S(["Read distance and both IR sensors"]) --> Q1{"Distance is<br/>2 to 14 cm?"}
    Q1 -- Yes --> F["⬆️ Forward, speed 130"]
    Q1 -- No --> Q2{"Right = 0<br/>Left = 1?"}
    Q2 -- Yes --> T1["↩️ Turn Left branch, speed 150"]
    Q2 -- No --> Q3{"Right = 1<br/>Left = 0?"}
    Q3 -- Yes --> T2["↪️ Turn Right branch, speed 150"]
    Q3 -- No --> Q4{"Distance is<br/>over 15 cm?"}
    Q4 -- Yes --> X["🛑 Stop"]
    Q4 -- No --> K["⏸️ Keep doing the last action"]
    F --> S
    T1 --> S
    T2 --> S
    X --> S
    K --> S
```

## 🎮 Be the robot

You are Anugami. Pick what to do, then open the answer.

<details>
<summary><b>Level 1:</b> a hand is 10 cm in front of you. Both IR sensors read 1.</summary>
<br>

⬆️ **Drive forward.** 10 cm is inside the 2 to 14 cm window, and that rule is checked first.

</details>

<details>
<summary><b>Level 2:</b> the distance is 60 cm. Right IR reads 0 and left IR reads 1.</summary>
<br>

↩️ **Run the "Turn Left" branch.** Motors 1 and 2 go forward, motors 3 and 4 go backward, for at least 150 ms.

</details>

<details>
<summary><b>Level 3:</b> the distance is 80 cm. Both IR sensors read 1.</summary>
<br>

🛑 **Stop.** Nobody is close enough to follow.

</details>

<details>
<summary><b>Boss level:</b> you were driving forward, and now the ultrasonic sensor hears no echo at all. Both IR sensors read 1.</summary>
<br>

⏸️ **Keep driving forward!** NewPing returns `0` when there is no echo. Zero is not in the 2 to 14 cm window and is not over 15, so no rule matches and the motors keep their last command. This is a known gap in the sketch, listed under [Limitations](#-limitations-and-next-steps).

</details>

## 🧬 Evolution

```mermaid
flowchart LR
    A["<b>Mark 1</b><br/>Chocolate box lid<br/>4 × AA, 6V"] -- "lid bent,<br/>too little power" --> B["<b>Mark 2</b><br/>Cardboard base<br/>2 × 9V"]
    B -- "cardboard wore out,<br/>still too little power" --> C["<b>Mark 3</b><br/>Metal plate<br/>4 × 9V"]
```

| Mark 1: The Initiative | Mark 2: Raw Version | Mark 3: The Successor |
|:---:|:---:|:---:|
| <img src="images/mark-1.jpg" alt="Mark 1 with AA batteries on a plastic lid" width="250"> | <img src="images/mark-2.jpg" alt="Mark 2 on a cardboard base with two 9V batteries" width="250"> | <img src="images/mark-3-front.jpg" alt="Mark 3 seen from the front" width="250"> |
| Proved the idea on the lid of a chocolate box. | Measured cardboard base and more power. | Metal plate designed as a 3D model and made by a local iron worker. |

<details>
<summary>📸 <b>More photos</b></summary>
<br>

| Following a hand (Mark 2) | Mark 3 from above | Mark 3 underside |
|:---:|:---:|:---:|
| <img src="images/following-hand.jpg" alt="Robot reacting to a hand" width="250"> | <img src="images/mark-3-top.jpg" alt="Mark 3 seen from above" width="250"> | <img src="images/mark-3-underside.jpg" alt="Four motors and four 9V batteries under the plate" width="250"> |

</details>

## 🔧 Build it yourself

<details open>
<summary><b>Step 1: Collect the parts</b></summary>
<br>

| Part | Quantity |
|---|:---:|
| Arduino Uno | 1 |
| L293D motor driver shield | 1 |
| Ultrasonic sensor (HC-SR04) | 1 |
| Infrared sensor module | 2 |
| Servo motor | 1 |
| TT gear motor and wheel | 4 each |
| 9V battery and connector | 4 on Mark 3 |
| DC power switch | 1 |
| Jumper wires | a bunch |
| Base plate, metal or cardboard | 1 |

</details>

<details>
<summary><b>Step 2: Wire it up</b></summary>
<br>

<img src="images/wiring.jpg" alt="Wiring diagram for the motors, servo, sensors and battery" width="800">

| Connect | To |
|---|---|
| Ultrasonic ECHO | `A0` |
| Ultrasonic TRIG | `A1` |
| Right IR OUT | `A2` |
| Left IR OUT | `A3` |
| Servo signal | `10` |
| Motors 1 to 4 | `M1` to `M4` on the shield |
| Battery, through the switch | `+M` and `GND` on the shield |

</details>

<details>
<summary><b>Step 3: Upload the code</b></summary>
<br>

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. In the Library Manager, install **NewPing** and **Adafruit Motor Shield library** (version 1, which provides `AFMotor.h`). Install **Servo** too if it is missing.
3. Open [`Arduino_Follow_Me_Robot.ino`](Arduino_Follow_Me_Robot/Arduino_Follow_Me_Robot.ino).
4. Choose **Arduino Uno** and your port, then press **Upload**.

</details>

<details>
<summary><b>Step 4: Take it for a walk</b></summary>
<br>

1. Put the robot on the floor and switch it on. The sensor head sweeps once from side to side.
2. Hold your hand about 10 cm in front of it. It should roll toward you.
3. Move your hand to one side to make it turn.
4. Move away. It should stop.

</details>

## 🩺 Troubleshooting

<details>
<summary>The wheels hum or barely move</summary>
<br>

This was the main problem with Mark 1 and Mark 2, and the cause was too little power. Try fresh batteries first.

</details>

<details>
<summary>It turns away from you</summary>
<br>

Check that the left and right IR sensors are not swapped, and that no motor is wired backward.

</details>

<details>
<summary>It never reacts</summary>
<br>

Open the Serial Monitor at **9600 baud**. The sketch prints `distance`, `RIGHT` and `LEFT` on every pass, so you can see which sensor is silent.

</details>

<details>
<summary><code>AFMotor.h: No such file or directory</code></summary>
<br>

Install version 1 of the Adafruit Motor Shield library. Version 2 is for a different shield.

</details>

## 🚧 Limitations and next steps

- Anugami follows the nearest object, not a particular person.
- It moves forward only when something is under 15 cm away.
- It does not steer around obstacles.
- With no ultrasonic echo, it can repeat its last movement instead of stopping.

**Ideas for the next version**

- [ ] Stop when there is no echo
- [ ] Camera
- [ ] Bluetooth module
- [ ] Notification alerts
- [ ] Adjustable following distance and speed

## 📚 Project documents

These were submitted under the college title "Human Following System".

| 📄 [Report](docs/project-report.pdf) | 🖼️ [Poster](docs/poster.pdf) | 📽️ [Slides](docs/slides.pdf) |
|:---:|:---:|:---:|
| 17 pages | 1 page, A2 | 8 slides |

## 🙌 Credits

**Anugami robot, report, poster and slides:** Daksh Nandoskar and Jainam Gandhi, for *Fundamentals of IoT* at SAL Institute of Diploma Studies, Ahmedabad.

**Arduino sketch:** created by **DIY Builder** (Instagram: `diy.builder`), version 1.1, 7 March 2022. We used it to run Anugami. It is not our own code, and the original header is kept in the file. The sketch came without a license, so ask its author before reusing it.
