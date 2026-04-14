# Daynamic-inductive-power-transfer-EV-vehicles
The system works based on the principle of electromagnetic induction, where power is transferred wirelessly from transmitter coils embedded in the road to receiver coils mounted on the vehicle

// Blynk credentials
#define BLYNK_TEMPLATE_NAME "Wireless Car Charging"
#define BLYNK_AUTH_TOKEN "AahUlLCbobUW1wNRW3lD2RvzTF9-viy6"
#define BLYNK_TEMPLATE_ID "TMPL3UNuiJPWL"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// WiFi credentials
char ssid[] = "Smart Bin";
char pass[] = "7899262648";   // Updated password

// LCD setup
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Ultrasonic pins
const int trigPin = D5;
const int echoPin = D6;

// Buzzer & Relay
const int buzzerPin = D7;
const int relayPin = D3;

// Variables
long duration;
int distance;
bool carDetected = false;
bool manualControl = false;
bool chargingActive = false;
bool autoModeCharging = false;
int chargeTime = 10;
int manualChargeTime = 10;
int remainingTime = 0;

BlynkTimer timer;
int countdownTimerID = -1;
int updateTimerID = -1;
unsigned long chargingStartTime = 0;

// Virtual pins
#define VPIN_TIME V1
#define VPIN_SWITCH V2
#define VPIN_LED V3

void startCharging(bool isManual);
void stopCharging();

BLYNK_WRITE(VPIN_TIME) {
  manualChargeTime = param.asInt();
  if (manualChargeTime < 1) manualChargeTime = 10;
  Serial.print("Manual charge time set to: ");
  Serial.println(manualChargeTime);
}

BLYNK_WRITE(VPIN_SWITCH) {
  manualControl = param.asInt();

  if (manualControl) {
    startCharging(true);
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Manual Mode");
    lcd.setCursor(0, 1);
    lcd.print("Charging ON");
  } else {
    stopCharging();
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Manual Mode");
    lcd.setCursor(0, 1);
    lcd.print("Charging OFF");
  }

  timer.setTimeout(2000L, []() {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Smart Car");
    lcd.setCursor(0, 1);
    lcd.print("Charging System");
  });
}

int getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH, 25000);
  int dist = duration * 0.034 / 2;
  if (dist == 0 || dist > 100) dist = 100;
  return dist;
}

void startCharging(bool isManual) {
  if (chargingActive) return;

  chargingActive = true;
  digitalWrite(relayPin, HIGH);
  Blynk.virtualWrite(VPIN_LED, 255);
  Blynk.virtualWrite(VPIN_SWITCH, 1);

  autoModeCharging = !isManual;
  int activeTime = isManual ? manualChargeTime : chargeTime;
  remainingTime = activeTime;
  chargingStartTime = millis();

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Charging Started");
  lcd.setCursor(0, 1);
  lcd.print("Time Left: ");
  lcd.print(remainingTime);
  lcd.print("s");

  digitalWrite(buzzerPin, HIGH);
  delay(800);
  digitalWrite(buzzerPin, LOW);

  if (countdownTimerID != -1) timer.deleteTimer(countdownTimerID);
  if (updateTimerID != -1) timer.deleteTimer(updateTimerID);

  countdownTimerID = timer.setTimeout(activeTime * 1000L, stopCharging);

  updateTimerID = timer.setInterval(1000L, []() {
    if (chargingActive) {
      remainingTime = (remainingTime > 0) ? remainingTime - 1 : 0;
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Charging...");
      lcd.setCursor(0, 1);
      lcd.print("Time Left: ");
      lcd.print(remainingTime);
      lcd.print("s");

      if (remainingTime <= 0) stopCharging();
    }
  });
}

void stopCharging() {
  if (!chargingActive) return;

  chargingActive = false;
  autoModeCharging = false;
  digitalWrite(relayPin, LOW);
  Blynk.virtualWrite(VPIN_LED, 0);
  Blynk.virtualWrite(VPIN_SWITCH, 0);

  if (updateTimerID != -1) {
    timer.deleteTimer(updateTimerID);
    updateTimerID = -1;
  }

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Charging Stopped");
  lcd.setCursor(0, 1);
  lcd.print("Auto/Manual OFF");

  digitalWrite(buzzerPin, HIGH);
  delay(400);
  digitalWrite(buzzerPin, LOW);

  carDetected = false;
  manualControl = false;
  autoModeCharging = false;

  timer.setTimeout(2000L, []() {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Smart Car");
    lcd.setCursor(0, 1);
    lcd.print("Charging System");
  });
}

void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  pinMode(relayPin, OUTPUT);

  digitalWrite(buzzerPin, LOW);
  digitalWrite(relayPin, LOW);

  lcd.setCursor(0, 0);
  lcd.print("Smart Car");
  lcd.setCursor(0, 1);
  lcd.print("Charging System");

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  Blynk.virtualWrite(VPIN_LED, 0);
}

void loop() {
  Blynk.run();
  timer.run();

  distance = getDistance();

  if (distance >= 3 && distance <= 5) {
    if (!carDetected && !manualControl && !chargingActive) {
      carDetected = true;
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Car Detected");
      lcd.setCursor(0, 1);
      lcd.print("Charging ON");
      startCharging(false);
    }
  } else {
    if (carDetected && !chargingActive && !manualControl) {
      carDetected = false;
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Smart Car");
      lcd.setCursor(0, 1);
      lcd.print("Charging System");
    }
  }

  delay(400);
}
