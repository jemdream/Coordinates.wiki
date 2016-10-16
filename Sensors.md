# Incremental rotary encoder


## Interfejs

- (2x) zasilanie wzmacniaczy operacyjnych; - szary + niebieski; 15V
- (1x) zasilanie układu; czarny; 5V 
- (1x) masa; biały; pojawia się również na wtyczkach od przewodu
- (2x) wyjście - przebieg sinusoidalny; -+ czerwony, żółty ; 1V
- (4x) przewody niezidentyfikowane; brązowy, pomarańczowy, zielony, różowy

## kolory ekranowanego przewodu
bialy - GND JP2
zolty - A
zielony - B
brazowy - 3,3V

## Sine wave

The signal is a sine wave, therefore it has to be converted into binary information. The voltage is symmetric 1V. 
It is possible to convert positive voltage into logical high, and negative into logical low levels.

![](http://www.next.gr/uploads/81/s20133192748479.jpg)

Given circuit reverts the states, so it requires another 4093B so the flow is mapped correctly. 

http://www.edn.com/design/sensors/4428904/Sine-Cosine-to-Digital-Conversion--Methods-and-Design-Challenges

https://www.google.pl/?ion=1&espv=2#q=sine%20to%20cmos%20converter

http://www.next.gr/converters/sine-to-square-wave/

## Getting out the signal

@ trello task

## Converted signal

@ trello task

## Rozwiązania

1. cala elektronika razem w pudelku za maszyna
2. uklady sin-to-square w obudowie enkodera, uc tam gdzie w poprzedniej koncepcji