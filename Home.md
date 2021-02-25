# Randbedingungen

    Timer 0
    Port und Timer hängen zusammen (Timer C0 -> PORTC)
    Port C: PIN 0/1/2/3
    Port D: PIN 0/1/2/3
    Port E: PIN 0/1/2/3
    Ports C/D können remapped werden so, dass Pin 0->4 / 1->5 / 2->6 / 3->7 wird
    Achtung beim remapping von Pin 0 und 1: Der PWM-Ausgang wird verodert mit dem Timer 1
    getestet: C0,C1,C2,C3,C4,!C5!,C6,C7
              D0,!D1!,!D2!,!D3!,D4,!D5!,!D6!,!D7!

