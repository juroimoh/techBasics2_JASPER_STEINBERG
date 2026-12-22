Arduino IDE Code:
```
const int trigPin = 9;
const int echoPin = 10;
const int soundPin = 2;

long duration;
int distance;

int previousFrequency = 0;
int count = 0;
int activeFrequency = 0;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(soundPin, OUTPUT);
}

void loop() {
  digitalWrite(trigPin, LOW); // This is code we used before during our introduction to the ultrasonic sensor
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);

  Serial.print("Duration ");
  Serial.print(duration);
  Serial.print(" microseconds | ");

  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  int frequency = 0;

  if (duration > 0) { // Distances and frequencies can all change according to preference and song
    if (distance >= 0 && distance < 0) {
      frequency = 523; // This is the C major scale (exact frequencies retrieved from Gemini)
    }
    if (distance >= 2 && distance < 4) {
      frequency = 587;
    }
    if (distance >= 5 && distance < 7) {
      frequency = 659;
    }
    if (distance >= 7 && distance < 10) {
      frequency = 698;
    }
    if (distance >= 10 && distance < 12) {
      frequency = 784;
    }
    if (distance >= 12 && distance < 17) {
      frequency = 880;
    }
    if (distance >= 17 && distance <= 18) {
      frequency = 988;
    }
    if (distance >= 18 && distance <= 19) {
      frequency = 1047;
    }
  }

  if (frequency == previousFrequency) { // Counts the repetitions of a measurement (providing a similar function to similar to INPUT_PULLUP to avoid inconsistent notes)
    count += 1;
  } else {
    previousFrequency = frequency;
    count = 1;
  }

  if (count >= 3 && activeFrequency != previousFrequency) { // Only swap sound once the same distance has been measured three times (continuation from above)
    activeFrequency = previousFrequency;
    if (activeFrequency > 0) { // Troubleshooting with Gemini on why buzzer made funny noises -> it should turn off when no frequency is present
      tone(soundPin, activeFrequency);
    } else {
      noTone(soundPin);
    }
  }

  delay(60); // Basic delay
}
```
