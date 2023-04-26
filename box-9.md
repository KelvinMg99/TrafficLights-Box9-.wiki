`
////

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