#Methods

  
##attach()  
_Arguments_: pin number (`byte/uint8_t`)  
_returns_: nothing (`void`)  
  
_Description_:  
initialize the Pin to which the LED is attached, as well as all internal variables.  
_Initialise le pin auquel la LED est assigné, ainsi que les variables internes_. 
  
##readPin()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
returns pin number to which LED is attached.  
_retourne le numéro de pin auquel la LED est assignée._  
  
##update()  
_arguments_: none  
_returns_: nothing (`void`)  
  
**IMPORTANT: To be called at each cycle in the main loop of the Arduino program ** 
  
_Description_:  
Depending on the setpoint of the LED and of its timers (on time, blink time) values,  
sets the LED to LOW (off) or HIGH (on) state.  
  
Works with the millis() timebase, expressed in milliseconds.  
millis() is initialized at Arduino startup.  
As this is an "unsigned long" (32 bits) variable type, this allows to get an  
absolute timebase lasting about 50 days, which is sufficient for non permanent  
applications.  
  
_En fonction de la consigne assignée à chaque LED et des valeurs des timers associés (durée d'allumage, fréquence de clignotement), positionne chaque LED à l'état bas (LOW / éteint) ou haut (HIGH / allumé)._  
  
_Fonctionne sur la base de temps millis() exprimée en millisecondes.  
millis() s'initialise à zéro au démarrage de l'Arduino.  
S'agissant d'une variable de type "unsigned long" (32 bits), permet de disposer d'une  
base de temps absolu d'environ 50 jours, ce qui est suffisant pour les applications  
non permanentes._  
  
see: [https://www.arduino.cc/en/Reference/Millis](https://www.arduino.cc/en/Reference/Millis)  
  
##handleBlinking()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
handles blinking of the LED, if required. Otherwise turn on LED.  
_gère le clignotement de la LED, si besoin. Sinon allume la LED_.  
  
##off()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
turn off LED.  
_éteint la LED_.  
  
##on()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
turn on LED. Light up!  
_allume la LED_.  
  
##setPermanent()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
Set the LED setpoint to be permanent (no time out) - overrides setTimer.  
_Consigne allumage permanent (pas de temporisation) - invalide setTimer_.  
  
##setTimer()  
_arguments_: timer value in ms (`unsigned long`)  
_returns_: nothing (`void`)  
  
_Description_:  
Set timer, expressed in ms - overrides setPermanent.  
_Initialise la temporisation (en ms) - invalide setPermanent_.  
  
##setFixed()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
Set fixed lighting - overrides setBlink and other effects.  
_Consigne allumage fixe - invalide setBlink et autres effets_.  
  
##setBlink()  
_arguments_: blinking period in ms (`unsigned int/uint16_t`)  
_returns_: nothing (`void`)  
  
_Description_:  
Set blink period, expressed in ms  
LED in ON during "BlinkTime", then OFF during "BlinkTime", etc. - overrides setFixed  
will start blinking using the current setpoint (starting cycle OFF if setpoint is OFF and vice versa)  
_Initialise la période de clignotement (en ms)  
la LED est allumée pendant "BlinkTime", puis éteinte pendant "BlinkTime", etc.  - invalide setFixed.  
commencera à clignoter en utilisant la consigne courante (cycle commençant éteint si la consigne est à OFF et vice versa)_  
  
##memSetpoint()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
memorize current setpoint.  
_mémorise la consigne courante_.  
  
##memOn()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
memorize setpoint ON, fixed, permanent.  
_mémorise l'état allumé, fixe et permanent_.  
  
##memOff()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
memorize setpoint OFF, fixed, permanent.  
_mémorise l'état éteint, fixe et permanent_.  
  
##restoreSetpoint()  
_arguments_: none  
_returns_: nothing (`void`)  
  
_Description_:  
restore memorized setpoint.  
_rétablit l'état mémorisé_.  