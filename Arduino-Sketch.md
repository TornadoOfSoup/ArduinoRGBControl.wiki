This probably isn't where this should go, but:

      int redPin = 11;
    int greenPin = 10;
    int bluePin = 9;
  
    int led2 = 3;
    int led3 = 5;
    int led1 = 6;
  
    void setup() {
      pinMode(redPin, OUTPUT);
      pinMode(greenPin, OUTPUT);
      pinMode(bluePin, OUTPUT);
  
      pinMode(led1, OUTPUT);
      pinMode(led2, OUTPUT);
      pinMode(led3, OUTPUT);
  
      Serial.begin(115200);
      Serial.setTimeout(50);
    }
  
    void loop() {
      String text = Serial.readString();
      if (text.length() > 0) {
        if (text.startsWith("bg")) {
          if (text.equals("bg on")) {
            bgLightsOn();
          } else if (text.equals("bg off")) {
            bgLightsOff();
          } else if (isDigit(text.charAt(3))) {
            text.replace("bg ", "");
            bgLightsBrightness(text.toInt());
          }
        } else {
        int red = text.substring(0,3).toInt();
        int green = text.substring(4,7).toInt();
        int blue = text.substring(8,11).toInt();
        setColor(red, green, blue);
        }
      }
    }
  
    void setColor(int red, int green, int blue)
    {
      #ifdef COMMON_ANODE
        red = 255 - red;
        green = 255 - green;
        blue = 255 - blue;
      #endif
      analogWrite(redPin, red);
      analogWrite(greenPin, green);
      analogWrite(bluePin, blue);
    }
  
    void bgLightsOn()
    {
      digitalWrite(led1, HIGH);
      digitalWrite(led2, HIGH);
      digitalWrite(led3, HIGH);
    }
  
    void bgLightsOff()
    {
      digitalWrite(led1, LOW);
      digitalWrite(led2, LOW);
      digitalWrite(led3, LOW);
    }
  
    void bgLightsBrightness(int brightness)
    {
      analogWrite(led1, brightness);
      analogWrite(led2, brightness);
      analogWrite(led3, brightness);
    }