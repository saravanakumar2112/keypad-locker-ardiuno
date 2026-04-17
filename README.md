# keypad-locker-ardiuno
Based on the code provided, this program is designed to create an automated proximity-based barrier or lid system (commonly used for things like automatic trash cans or smart gates).  Essentially, it uses an ultrasonic sensor to "see" if an object is nearby and then triggers a physical movement and a visual signal.  How it Works
code:
Keypad locker 
code:
#include <Keypad.h>
const byte row = 4;
const byte col = 4;
const int redled = 10;
const int greenled = 11;
const int piezo = 12;
char numPad[row][col] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPin[row] = {9,8,7,6};
byte colPin[col] = {5,4,3,2};
String password = "0000";
String vstup = "";
Keypad okeypad = Keypad(makeKeymap(numPad), rowPin, colPin, row, col);
void setup() {
  pinMode(redled, OUTPUT);
  pinMode(greenled, OUTPUT);
  pinMode(piezo, OUTPUT);
  digitalWrite(redled, HIGH);
  Serial.begin(9600);
  Serial.println("Enter passcode:");
}
void loop() {

  char okey = okeypad.getKey();

  if (okey) {
    if (vstup.length() < 4) {
      Serial.print("*");
      vstup += okey;
    }
  }

  if (vstup.length() == 4) {

    delay(500);

    if (password == vstup) {
      Serial.println("\npermissionGranted");

      digitalWrite(redled, LOW);
      digitalWrite(greenled, HIGH);

      tone(piezo, 500);
      delay(200);
      noTone(piezo);
    }
    else {
      Serial.println("\nWrong passcode");

      digitalWrite(redled, HIGH);
      digitalWrite(greenled, LOW);

      tone(piezo, 1000);
      delay(800);
      noTone(piezo);
    }

    delay(1500);

    vstup = "";
    Serial.println("Enter passcode:");

    digitalWrite(redled, HIGH);
    digitalWrite(greenled, LOW);
  }
}


