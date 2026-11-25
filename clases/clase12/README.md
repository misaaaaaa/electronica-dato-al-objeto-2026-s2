# Clase 12 - 28 octubre

## código de ejemplo para josefina

![](./imagenes/arduino-nokia5110.png)

NOTA: la resistencia de 330 puede ser de 220 o 100

código de ejemplo

```arduino
#include <Adafruit_GFX.h> 
#include <Adafruit_PCD8544.h> //DESCARGAR ESTA BIBLIOTECA

// CLK, DIN, DC, CE, RST
Adafruit_PCD8544 display(7, 6, 5, 4, 3);

void setup() {
  display.begin();
  display.setContrast(50);   // ajusta entre ~40 y 60 según tu módulo
  display.clearDisplay();
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("Hola mundo");
  display.drawRect(0, 20, 84, 20, BLACK);
  display.display();         // sin esto no aparece nada
}

void loop() {}
```