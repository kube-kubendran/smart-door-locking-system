#include <Keypad.h>
#include <LiquidCrystal.h>
#include <Servo.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

Servo doorServo;
int servoPin = 9;

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {A0, A1, A2, A3};
byte colPins[COLS] = {A4, A5, 13, 10};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);


String password = "2121"; 
String input = "";

void setup() {
  lcd.begin(16, 2);
  lcd.print("Enter Password:");

  doorServo.attach(servoPin);
  doorServo.write(180);
}

void loop() {
  char key = keypad.getKey();

  if (key) {
    if (key == '#') {
      checkPassword(); 
    }
    else if (key == '*') {
      input = "";
      lcd.clear();
      lcd.print("Enter Password:");
    }
    else {
      input += key;
      lcd.setCursor(0, 1);
      lcd.print(""); 
      for (int i = 0; i < input.length(); i++) {
        lcd.print('*');
      }
    }
  }
}

void checkPassword() {
  lcd.clear();
  if (input == password) {
    lcd.print("Access Granted");
    lcd.setCursor(0, 1);
    lcd.print("Door Opening...");
    doorServo.write(180);    
    delay(4000);             
    doorServo.write(90);    
    lcd.clear();
    lcd.print("Door Locked");
    delay(2000);
  } else {
    lcd.print("Access Denied");
    lcd.setCursor(0, 1);
    lcd.print("Try Again!");
    delay(2000);
  }
  input = ""; 
  lcd.clear();
  lcd.print("Enter Password:");
}
