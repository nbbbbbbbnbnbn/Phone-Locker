---
title: "Phone Locker"
github: "https://github.com/nbbbbbbbnbnbn/Phone-Locker"
description: "A locked box which you put your phone in, set a timer, and your phone will be locked in their until the timer goes off. And it is to make people doomscroll less on social media."
created_at: "2026-12-15"
total_time: "2h 18m"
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
