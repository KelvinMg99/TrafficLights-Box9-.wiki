Added code for buzzer functionality

int RedLed = 10;
int YellowLed = 9;
int GreenLed = 8;

int Button = 11;

int Buzzer = 13;                                                                                                                                                           

void setup() {
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);
}

void loop() {
  tone(Buzzer, 100, 500);
  ChangeLights();
  ButtonPressed();
}

void ChangeLights() {
  digitalWrite(YellowLed, LOW);
  digitalWrite(GreenLed, HIGH);
  delay(1000);

  digitalWrite(GreenLed, LOW);
  digitalWrite(YellowLed, HIGH);
  delay(1000);

  digitalWrite(YellowLed, LOW);
  digitalWrite(RedLed, HIGH);
  delay(1000);

  digitalWrite(RedLed, LOW);
  digitalWrite(YellowLed, HIGH);
  delay(1000);
}

void ButtonPressed() {
  if (digitalRead(Button) == HIGH) {
    digitalWrite(GreenLed, HIGH);
    digitalWrite(YellowLed, HIGH);
    digitalWrite(RedLed, HIGH);
    delay(2000);
    digitalWrite(GreenLed, LOW);
    digitalWrite(YellowLed, LOW);
    digitalWrite(RedLed, LOW);
  }
}
`

(4/26/2023)

The code is cleaned up and the buzzer now plays jiggle bells

int GreenLed = 8;
int YellowLed = 9;
int RedLed = 10;

int Button = 11;

int Buzzer = 5;
                                                                                                                                                           
int melody[] = {  659, 659, 659, 0,   659, 659, 659, 0,   659, 659, 659, 0,  523, 659, 783, 0};
int noteDurations[] = {200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 400};


void setup() {
  Serial.begin(9600);
  
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);
  
  pinMode(Button, INPUT);
  pinMode(Buzzer, OUTPUT);
}

void loop() {
  ChangeLights();
}

void ChangeLights() {
  digitalWrite(YellowLed, LOW);
  digitalWrite(GreenLed, HIGH);
  bells();
  delay(320);
  
  digitalWrite(GreenLed, LOW);
  digitalWrite(YellowLed, HIGH);
  delay(5000);
  
  digitalWrite(YellowLed, LOW);
  digitalWrite(RedLed, HIGH);
    
  for (int i = 0; i < 50; i++) {
    ButtonPressed();
    delay(100);
  }
  
  digitalWrite(RedLed, LOW);
  digitalWrite(YellowLed, HIGH);
  delay(5000);
}

void ButtonPressed() {
  if (digitalRead(Button) == HIGH) {
    delay(100);
    if (digitalRead(Button) == HIGH) {
      Serial.println("Button Pressed");
      delay(1000);
      digitalWrite(RedLed, LOW);
      digitalWrite(YellowLed, HIGH);
      delay(1000);
      ChangeLights();
    }
  } 
}

void bells() {
  for (int i = 0; i < 16; i++) {
    int duration = noteDurations[i];
    if (melody[i] == 0) {
      noTone(Buzzer);
    } else {
      tone(Buzzer, melody[i], duration);
    }
    delay(duration * 1.3);
  }
}

(4/28/2023)

Added functions and started working on the junction buttons

int GreenLed = 8;
int YellowLed = 9;
int RedLed = 10;

int Button1 = 6;
int Button2 = 11;

int Buzzer = 7;
                                                                                                                                                           
int melody[] = {  659, 659, 659, 0,   659, 659, 659, 0,   659, 659, 659, 0,  523, 659, 783, 0};
int noteDurations[] = {200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 400};

void setup() {
  Serial.begin(9600);
  
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);

  pinMode(Button1, INPUT);
  pinMode(Button2, INPUT);
  pinMode(Buzzer, OUTPUT);
}

void loop() {
  int Data = analogRead(A1);
  ChangeLights();
}

void ChangeLights() {
  Off(YellowLed);
  On(GreenLed);
  bells();
  delay(320);
  
  Off(GreenLed);
  On(YellowLed);
  delay(2000);
  
  Off(YellowLed);
  On(RedLed);
    
  for (int i = 0; i < 5000; i++) {
    ButtonPressed();
    delay(1);
  }
  
  Off(RedLed);
  On(YellowLed);
  delay(5000);
}

void On(int Led) {
  digitalWrite(Led, HIGH);
}

void Off(int Led) {
  digitalWrite(Led, LOW);
}

void ButtonPressed() {
  if (digitalRead(Button2) == HIGH) {
    delay(100);
    if (digitalRead(Button2) == HIGH) {
      Serial.println("Button Pressed");
      delay(1000);
      Off(RedLed);
      On(YellowLed);
      delay(1000);
      ChangeLights();
    }
  } 
}

void bells() {
  for (int i = 0; i < 16; i++) {
    int duration = noteDurations[i];
    if (melody[i] == 0) {
      noTone(Buzzer);
    } else {
      tone(Buzzer, melody[i], duration);
    }
    delay(duration * 1.3);
  }
}

(5/1/2023)

Changed code ever so slightly 

 int GreenLed = 8;
int YellowLed = 9;
int RedLed = 10;

int Button = 7;

//int Buzzer = 7;
                                                                                                                                                           
int melody[] = {  659, 659, 659, 0,   659, 659, 659, 0,   659, 659, 659, 0,  523, 659, 783, 0};
int noteDurations[] = {200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 400};

void setup() {
  Serial.begin(9600);
  
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);

  pinMode(Button, INPUT);
  //pinMode(Buzzer, OUTPUT);
}

void loop() {
  int Data = analogRead(A1);
  ChangeLights();
}

void ChangeLights() {
  Off(YellowLed);
  On(GreenLed);
  //bells();
  //delay(320);
  delay(5000);
    
  Off(GreenLed);
  On(YellowLed);
  delay(5000);
  
  Off(YellowLed);
  On(RedLed);
    
  for (int i = 0; i < 5000; i++) {
    ButtonPressed();
    delay(1);
  }
  
  Off(RedLed);
  On(YellowLed);
  delay(5000);
}

void On(int Led) {
  digitalWrite(Led, HIGH);
}

void Off(int Led) {
  digitalWrite(Led, LOW);
}

void ButtonPressed() {
  if (digitalRead(Button) == HIGH) {
    delay(100);
    if (digitalRead(Button) == HIGH) {
      Serial.println("Button Pressed");
      delay(1000);
      Off(RedLed);
      On(YellowLed);
      delay(1000);
      ChangeLights();
    }
  } 
}

void bells() {
  for (int i = 0; i < 16; i++) {
    int duration = noteDurations[i];
    if (melody[i] == 0) {
      //noTone(Buzzer);
    } else {
      //tone(Buzzer, melody[i], duration);
    }
    delay(duration * 1.3);
  }
}

(5/2/2023)

int GreenLed = 8;
int YellowLed = 9;
int RedLed = 10;

int OurButton = 11;

int Buzzer = 12;
                                                                                                                                                           
int melody[] = {  659, 659, 659, 0,   659, 659, 659, 0,   659, 659, 659, 0,  523, 659, 783, 0};
int noteDurations[] = {200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 200, 200, 200, 400, 400};

void setup() {
  Serial.begin(9600);
  
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);

  pinMode(OurButton, INPUT);
  pinMode(Buzzer, OUTPUT);
}

void loop() {
  ChangeLights();
}

void ChangeLights() {
  Off(YellowLed);
  On(GreenLed);
  bells();
  delay(320);
    
  Off(GreenLed);
  On(YellowLed);
  delay(2000);
  
  Off(YellowLed);
  On(RedLed);
    
  for (int i = 0; i < 5000; i++) {
    Serial.println(i);
    ButtonPressed();
    delay(1);
  }
  
  Off(RedLed);
  On(YellowLed);
  delay(5000);
}

void On(int Led) {
  digitalWrite(Led, HIGH);
}

void Off(int Led) {
  digitalWrite(Led, LOW);
}

void ButtonPressed() {
  if (digitalRead(OurButton) == HIGH) {
    delay(1000);
    if (digitalRead(OurButton) == HIGH) {
      Serial.println("Button Pressed");
      delay(2000);
      Off(RedLed);
      On(YellowLed);
      delay(2000);
      ChangeLights();
    }
  } 
}

void bells() {
  for (int i = 0; i < 16; i++) {
    int duration = noteDurations[i];
    if (melody[i] == 0) {
      noTone(Buzzer);
    } else {
      tone(Buzzer, melody[i], duration);
    }
    delay(duration * 1.3);
  }
}

(5/4/2023)

int GreenLed = 8;
int YellowLed = 9;
int RedLed = 10;

int OurButton = 11;
int TheirButton = 13;

int Buzzer = 12;

void setup() {
  Serial.begin(9600);
  
  pinMode(RedLed, OUTPUT);
  pinMode(YellowLed, OUTPUT);
  pinMode(GreenLed, OUTPUT);

  pinMode(OurButton, INPUT);
  pinMode(TheirButton, INPUT);
  
  pinMode(Buzzer, OUTPUT);
}

void loop() {
  ChangeLights();
}

void ChangeLights() {
  Off(YellowLed);
  On(GreenLed);
  tone(Buzzer,1000,1000);
  for (int i = 0; i <= 4000; i++) {
    Serial.println(i);
    TheirButtonPressed();
    delay(1);
  }
    
  Off(GreenLed);
  On(YellowLed);
  delay(2000);
  
  Off(YellowLed);
  On(RedLed);
    
  for (int i = 0; i <= 7000; i++) {
    Serial.println(i);
    OurButtonPressed();
    delay(1);
  }
}

void On(int Led) {
  digitalWrite(Led, HIGH);
}

void Off(int Led) {
  digitalWrite(Led, LOW);
}

void OurButtonPressed() {
  if (digitalRead(OurButton) == HIGH) {
    delay(1000);
    if (digitalRead(OurButton) == HIGH) {
      Serial.println("Our Button Pressed");
      Off(RedLed);
      ChangeLights();
    }
  } 
}

void TheirButtonPressed() {
  if (digitalRead(TheirButton) == HIGH) {
    delay(100);
    if (digitalRead(TheirButton) == HIGH) {
      Serial.println("Their Button Pressed");
      Off(RedLed);
      On(YellowLed);
      delay(2000);
      ChangeLights();
    }
  } 
}

(5/8/2023)

int GreenLed = 8; 
int YellowLed = 9; 
int RedLed = 10;

int OurButton = 11; 
int TheirButton = 13;

int Buzzer = 12;

void setup() { 
  Serial.begin(9600);

  pinMode(RedLed, OUTPUT); 
  pinMode(YellowLed, OUTPUT); 
  pinMode(GreenLed, OUTPUT);

  pinMode(OurButton, INPUT); 
  pinMode(TheirButton, INPUT);

  pinMode(Buzzer, OUTPUT); 
}

void loop() { 
  ChangeLights(); 
}

void ChangeLights() { 
  Off(RedLed); 
  On(GreenLed); 
  tone(Buzzer,500,1000); 
  
  for (int i = 0; i <= 800; i++) { 
  TheirButtonPressed(); 
  delay(1); 
  }

  Off(GreenLed); 
  On(YellowLed); 
  delay(2000);

  Off(YellowLed); 
  On(RedLed);
  
  for (int i = 0; i <= 1400; i++) { 
    OurButtonPressed(); 
    delay(1); 
  }
}

void On(int Led) { 
  digitalWrite(Led, HIGH); 
}

void Off(int Led) { 
  digitalWrite(Led, LOW); 
}

void OurButtonPressed() { 
  if (digitalRead(OurButton) == HIGH) { 
    for (int i = 0; i <= 200; i++) { 
      if (digitalRead(OurButton) == LOW) 
        return;
      delay(1); 
    } 
    if (digitalRead(OurButton) == HIGH) { 
      Serial.println("Our Button Pressed"); 
      Off(RedLed); 
      ChangeLights(); 
    } 
  } 
}

void TheirButtonPressed() { 
  if (digitalRead(TheirButton) == HIGH) { 
    for (int i = 0; i <= 200; i++) { 
      if (digitalRead(OurButton) == LOW) 
        return;
      delay(1); 
    }  
    if (digitalRead(TheirButton) == HIGH) { 
      Serial.println("Their Button Pressed"); 
      Off(GreenLed); 
      On(YellowLed); 
      delay(2000); 
      Off(YellowLed);
      On(RedLed);     
      for (int i = 0; i <= 1400; i++) { 
        OurButtonPressed(); 
        delay(1); 
      }
      ChangeLights(); 
    } 
  } 
}

(5/9/2020)

Redone code

// Variable used to store the state of the Walk Push Button
int  WalkRequest = 0;  
const  int WalkButton = 2;
const int RedPedLED = 6;
const int GreenPedLED = 7;

//  Setup for Traffic Light #1 
const int Red1LED =  8;
const int Yellow1LED = 9;
const int Green1LED = 10;

//  Setup for Traffic Light #2
const int Red2LED = 11;
const int Yellow2LED  = 12;
const int Green2LED = 13;

//setup for buzzer
int buzzerPin = 3;

// Setup for watching button
volatile  int buttonState = 0;  // variable for watching the pushbutton status.

// Sets all LED's, button and buzzer as OUTPUT
void setup() {
  pinMode(RedPedLED, OUTPUT);  
  pinMode(GreenPedLED, OUTPUT);
  pinMode(Red1LED,  OUTPUT);
  pinMode(Yellow1LED, OUTPUT);
  pinMode(Green1LED, OUTPUT);
  pinMode(Red2LED, OUTPUT);
  pinMode(Yellow2LED, OUTPUT);
  pinMode(Green2LED,  OUTPUT);
  pinMode(WalkButton, INPUT);  
  pinMode(buzzerPin, OUTPUT);

  attachInterrupt(0, pin_ISR, CHANGE);  //  Watches in the background for a  button press

  // Set Initial  state of all red LED's to HIGH
  digitalWrite (Red1LED, HIGH);
  digitalWrite  (Red2LED, HIGH);
  digitalWrite (RedPedLED, HIGH);
}

void  loop() {

  // Traffic light #1 Timing
  delay(2500);  //  2.5 Seconds of Red
  digitalWrite(Red1LED, LOW);  //  Sets Red1 OFF Green ON
  digitalWrite(Green1LED, HIGH);
  delay(7000);  // 7 Seconds of Green
  digitalWrite(Green1LED, LOW);  //  Sets Green1 OFF  Yellow ON
  digitalWrite(Yellow1LED, HIGH);
  delay(3500);  // 3.5 Seconds  of Yellow
  digitalWrite(Yellow1LED, LOW);  //  Sets Yellow1 OFF Red ON
  digitalWrite(Red1LED,  HIGH);

  if (WalkRequest == 1) {  //  If the button has been pressed
    WalkCycle();  //  Exit main loop and run WalkCycle
  }

  // Traffic light #2 Timing
  delay(2500);  //  2.5 Seconds of Red
  digitalWrite(Red2LED,  LOW); digitalWrite(Green2LED, HIGH);  //  Sets Red2 OFF Green ON
   delay(7000);  // 7 Seconds of Green
  digitalWrite(Green2LED, LOW); digitalWrite(Yellow2LED,  HIGH);  //  Sets Green2 OFF Yellow ON
  delay(3500);  // 3.5 Seconds of Yellow
  digitalWrite(Yellow2LED, LOW); digitalWrite(Red2LED, HIGH);  //  Sets Yellow2  OFF Red ON

  if (WalkRequest == 1) {  //  If the button has been pressed
    WalkCycle();  //  Exit main loop and run WalkCycle 
  }
}
void  WalkCycle() {
  delay(2500);  //  2.5 Second delay before "WALK" begins
  digitalWrite (GreenPedLED, HIGH); digitalWrite (RedPedLED, LOW);  // Turn on Green  Pedestrian Light

// Play 4 random notes with the buzzer
  for (int i = 0; i < 4; i++) {
    int note = random(500, 1500);
    int duration = (300);
    tone(buzzerPin, note, duration);
    delay(duration + 20); // add a short pause between notes
  }

  delay (5000);  // 15 Second delay to allow crossing street  
  digitalWrite (GreenPedLED, LOW); digitalWrite(WalkButton, LOW);  // Turn off Green  Pedestrian Light
  delay(250);
  for (int x = 0; x < 10; x++) {  // Flash Green Ped LED 10 times
    digitalWrite(GreenPedLED, HIGH);
    delay(750);
    digitalWrite(GreenPedLED,  LOW);
    delay(259);
  }
  digitalWrite(RedPedLED, HIGH);
  WalkRequest  = 0; //  Reset Push Button
  asm volatile ("  jmp 0");  // back to the top
}

//This is part of the button watching code
void  pin_ISR() {
  buttonState = digitalRead(WalkButton);
  (WalkRequest = 1);  //  This means the walk button has been pressed
}