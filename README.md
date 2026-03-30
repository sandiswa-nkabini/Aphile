# Aphile
// Motor Driver Pins (L298N)
int ENA = 5; // Left motor speed (PWM)
int IN1 = 6; // Left motor direction
int IN2 = 7;
int ENB = 10; // Right motor speed (PWM)
int IN3 = 8; // Right motor direction
int IN4 = 9;
 
// IR Sensor Pins
int leftSensor = 2;
int rightSensor = 3;

void setup() {
  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(ENB, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(leftSensor, INPUT);
  pinMode(rightSensor, INPUT);
}

void loop() {
  int leftValue = digitalRead(leftSensor);
  int rightValue = digitalRead(rightSensor);

  if (leftValue == 0 && rightValue == 0) {
    forward();
  } else if (leftValue == 1 && rightValue == 0) {
    turnLeft();
  } else if (leftValue == 0 && rightValue == 1) {
    turnRight();
  } else {
    stopRobot();
  }
}

void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 150);
  analogWrite(ENB, 150);
}

void turnLeft() {
  digitalWrite(IN1, LOW
