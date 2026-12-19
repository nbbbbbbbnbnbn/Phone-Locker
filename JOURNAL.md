---
title: "Phone Locker"
github: "https://github.com/nbbbbbbbnbnbn/Phone-Locker"
description: "A locked box which you put your phone in, set a timer, and your phone will be locked in their until the timer goes off. And it is to make people doomscroll less on social media."
created_at: "2026-12-15"
total_time: "7h 12m"
---

# December 15, 2026: getting started on learning hardware stuff
<!-- fabricate:entry 6359 -->

I got started on learning about arduino and hardware stuff. 
I first found the website BenchTwin online which can help people learn the basics of hardware and i also got the arduino ide :D

![](https://fabricate.hackclub-assets.com/03e030b3d1280f96cf6022848d161f3cc9ad8bb896c0744b6481a525efdb4db5/image-png/Screenshot%202026-12-15%20at%206.11.14%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/a12fd03828e0de8d775c3102944e34ef4e945db422fde3523fd656c02f72570e/image-png/Screenshot%202026-12-15%20at%206.12.29%E2%80%AFPM.png)

**Total time spent: 1h**

# December 15, 2026 (entry 2): Got a very basic motor + button circuit working :D
<!-- fabricate:entry 6369 -->

I learned enough arduino to make a circuit that when a button is pressed, the motor will turn on and after 5 seconds will automatically turn off 
the code is 
// Blink the LED built into your board (LED_BUILTIN is pin 2 on an ESP32).
const int Button = 2;
const int Motor = 9;
unsigned long lock_start = 0;
bool lock_started = false;

void setup() {
  Serial.begin(115200);
  pinMode(Button, INPUT_PULLUP);
  pinMode(Motor, OUTPUT);
}

void loop() {
  static bool was_down = false;
  static bool is_on = digitalRead(Motor) == HIGH;
  bool button_down = digitalRead(Button) == LOW;
  
  if (!was_down && button_down) {
    is_on = !is_on;
    digitalWrite(Motor, is_on ? HIGH : LOW);
    if (is_on) {
      lock_started = true;
      lock_start = millis();
    }
  }
  
  if (millis() - lock_start >= 5000 && is_on) {
    is_on = false;
    digitalWrite(Motor, LOW);
    Serial.println("turned off");
  }
  
  was_down = button_down;
  
  if (is_on) {
    Serial.println("motor on");
  }
  delay(50);
}

![](https://fabricate.hackclub-assets.com/71f5911e930e271b4365c4819680a3c6ec578ac17a503d3361b08cd8684d83b8/image-png/Screenshot%202026-12-15%20at%207.57.16%E2%80%AFPM.png)

**Total time spent: 1h 18m**

# December 16, 2026: Finished a very basic prototype :DDDDDDDDDDDDDDD
<!-- fabricate:entry 6490 -->

I learnt about how to make the motor go reverse, how to use a motor driver and was able to get a very basic and bare prototype online working 

and this is the code
// Blink the LED built into your board (LED_BUILTIN is pin 2 on an ESP32).
const int Button = 2;
const int Motor_IN = 9;
const int Motor_OUT = 10;
unsigned long lock_time = 10000;

unsigned long lock_start = 0;
bool lock_started = false;

unsigned long motor_start = 0;
unsigned long motor_lock_time = 5000;

bool lock_cycle_done = true;

void setup() {
  Serial.begin(115200);
  pinMode(Button, INPUT_PULLUP);
  pinMode(Motor_IN, OUTPUT);
  pinMode(Motor_OUT, OUTPUT);
  Serial.println("IN   OUT");
}

void loop() {
  static bool was_down = false;
  static bool in_is_on = digitalRead(Motor_IN) == HIGH;
  static bool out_is_on = digitalRead(Motor_OUT) == HIGH;
  bool button_down = digitalRead(Button) == LOW;
  
  // Button Down, lock start, locked
  if (!was_down && button_down && !lock_started && lock_cycle_done) {
    lock_cycle_done = false;
    in_is_on = true;
    digitalWrite(Motor_IN, HIGH);
    lock_started = true;
    lock_start = millis();
    motor_start = millis();
  }
  
  // Detecting whether or not the locking time is up or not
  if (millis() - lock_start >= lock_time && lock_started) {
    motor_start = millis();
    out_is_on = true;
    digitalWrite(Motor_OUT, HIGH);
    lock_started = false;
  }
  
  was_down = button_down;
  
  // Detect whether the motor is done locking the thing or not
  if (millis() - motor_start >= motor_lock_time) {
    digitalWrite(Motor_IN, LOW);
    digitalWrite(Motor_OUT, LOW);

    if (out_is_on) {
      lock_cycle_done = true;
    }

    in_is_on = false;
    out_is_on = false;
  }
  
  // Easier visualization of the modes
  if (in_is_on && !out_is_on){
    Serial.println("(1, 0)");
  }else if (!in_is_on && out_is_on){
    Serial.println("(0, 1)");
  }else {
    Serial.println("(0, 0)");
  }
  
  
  
  delay(50);
}

![](https://fabricate.hackclub-assets.com/ff1ae2cb4c5557a975ecc66493edd5e3b83bd3e2e91b01185e24d9293e9b78e2/image-png/Screenshot%202026-12-16%20at%209.21.37%E2%80%AFPM.png)

**Total time spent: 1h 36m**

# December 17, 2026: Got some components
<!-- fabricate:entry 6655 -->

I was able to get my hands on the arduino r4 starter kit which had basic components i needed for my project like the arduino uno board, wires, a motor, a motor driver, buttons, etc.

![](https://fabricate.hackclub-assets.com/c5aa0f8a561a563120b6b58ee3ca488ebda29705246893a216ef3c084602ea5f/image-png/IMG_6309.png)

**Total time spent: 18m**

# December 18, 2026: Changed online build
<!-- fabricate:entry 6741 -->

Since some of the components I got in real life is different from the components I used online to plan my build, I changed the components online to test and check that the circuit still works.

![](https://fabricate.hackclub-assets.com/e56d880e92fb07e4298c6d5cb78854d5561b8a6caa83c6ea30f04346fa6dea69/image-png/Screenshot%202026-12-18%20at%207.26.59%E2%80%AFPM.png)

**Total time spent: 24m**

# December 19, 2026: Made very basic prototype in real life
<!-- fabricate:entry 6870 -->

Although I don't have the battery, the case, and the 3d printed parts yet, I made a very basic prototype of the inside circuit of what my final hardware project will have. And it was able to work.

![](https://fabricate.hackclub-assets.com/e31aacfb1d2f6090bc1b5262639376a566f659a1f4840c84c6b8d8495d155bd8/video-quicktime/IMG_6314.mov)

**Total time spent: 2h 36m**
