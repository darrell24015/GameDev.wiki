#Arduboy.h#

##Classes##

Arduboy - the Constructor

##Methods##

* start()
* display()
* clearDisplay()
* pressed(uint8_t buttons)
* not_pressed(uint8_t buttons)
* drawPixel(int x, int y, uint8_t color)
* getPixel(uint8_t x, uint8_t y)
* setCursor(int16_t x, int16_t y) - Sets the location of the screen cursor
* drawChar(int16_t x, int16_t y, unsigned char c, uint8_t color, uint8_t bg, uint8_t size) - Draws an ASCII character at a point
* setTextWrap(boolean w) - Sets whether text will wrap at screen edges
* drawCircle(int16_t x0, int16_t y0, int16_t r, uint8_t color)
* fillCircle(int16_t x0, int16_t y0, int16_t r, uint8_t color)
* drawCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername, uint8_t color) - Draws one or more "corners" of a circle
* fillCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername, int16_t delta, uint8_t color) - Draws one or both vertical halves of a filled-in circle
* drawLine(int16_t x0, int16_t y0, int16_t x1, int16_t y1, uint8_t color)

* drawFastVLine(int16_t x, int16_t y, int16_t h, uint8_t color) - draws a vertical line
* drawFastHLine(int16_t x, int16_t y, int16_t w, uint8_t color) - draws a horizontal line
* drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint8_t color)
* fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint8_t color)
* drawRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, uint8_t color)
* fillRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, uint8_t color)
* drawTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, uint8_t color)
* fillTriangle (int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, uint8_t color)
* drawChar(int16_t x, int16_t y, unsigned char c, uint8_t color, uint8_t bg, uint8_t size) - draws an ASCII character at a point
* drawBitmap(int16_t x, int16_t y, const uint8_t *bitmap, int16_t w, int16_t h, uint16_t color) -
Draws a bitmap from program memory to a specific X/Y location in white or black. This will be most commonly used for drawing sprites and other graphics on the screen.
* drawSlowXYBitmap(int16_t x, int16_t y, const uint8_t *bitmap, int16_t w, int16_t h, uint16_t color) - alternative function to draw a bitmap
* initRandomSeed() - Add this function to the void setup(), used to seed the random() function. 
