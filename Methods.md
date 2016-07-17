#Methods

  
##attach()  
_Arguments_: pin number (byte/uint8_t)  
_returns_: nothing (void)  
  
_Description_:  
initialize the Pin to which the LED is attached, as well as all internal variables.  
_Initialise le pin auquel la LED est assigné, ainsi que les variables internes.  _
  
##readPin()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
_returns_ pin number to which LED is attached.  
retourne le numéro de pin auquel la LED est assignée.  
  
##update()  
_arguments_: none  
_returns_: nothing (void)  
  
IMPORTANT: To be called at each cycle in the main loop of the Arduino program  
  
_Description:  
Depending on the setpoint of the LED and of its timers (on time, blink time) values,  
sets the LED to LOW (off) or HIGH (on) state.  
  
Works with the millis() timebase, expressed in milliseconds.  
millis() is initialized at Arduino startup.  
As this is an "unsigned long" (32 bits) variable type, this allows to get an  
absolute timebase lasting about 50 days, which is sufficient for non permanent  
applications.  
  
En fonction de la consigne assignée à chaque LED et des valeurs des timers  
associés (durée d'allumage, fréquence de clignotement),  
positionne chaque LED à l'état bas (LOW / éteint) ou haut (HIGH / allumé).  
  
Fonctionne sur la base de temps millis() exprimée en millisecondes.  
millis() s'initialise à zéro au démarrage de l'Arduino.  
S'agissant d'une variable de type "unsigned long" (32 bits), permet de disposer d'une  
base de temps absolu d'environ 50 jours, ce qui est suffisant pour les applications  
non permanentes.  
  
see: https://www.arduino.cc/en/Reference/Millis  
  
##handleBlinking()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
handles blinking of the LED, if required. Otherwise turn on LED.  
gère le clignotement de la LED, si besoin. Sinon allume la LED.  
  
##off()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
turn off LED.  
éteint la LED.  
  
##on()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
turn on LED. Light up!  
allume la LED.  
  
##setPermanent()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
Set the LED setpoint to be permanent (no time out) - overrides setTimer.  
Consigne allumage permanent (pas de temporisation) - invalide setTimer.  
  
##setTimer()  
_arguments_: timer value in ms (unsigned long)  
_returns_: nothing (void)  
  
_Description:  
Set timer, expressed in ms - overrides setPermanent.  
Initialise la temporisation (en ms) - invalide setPermanent.  
  
##setFixed()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
Set fixed lighting - overrides setBlink and other effects.  
Consigne allumage fixe - invalide setBlink et autres effets.  
  
##setBlink()  
_arguments_: blinking period in ms (unsigned int/uint16_t)  
_returns_: nothing (void)  
  
_Description:  
Set blink period, expressed in ms  
LED in ON during "BlinkTime", then OFF during "BlinkTime", etc. - overrides setFixed  
will start blinking using the current setpoint (starting cycle OFF if setpoint is OFF and vice versa)  
Initialise la période de clignotement (en ms)  
la LED est allumée pendant "BlinkTime", puis éteinte pendant "BlinkTime", etc.  - invalide setFixed.  
commencera à clignoter en utilisant la consigne courante (cycle commençant éteint si la consigne est à OFF et vice versa)  
  
##memSetpoint()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
memorize current setpoint.  
mémorise la consigne courante.  
  
##memOn()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
memorize setpoint ON, fixed, permanent.  
mémorise l'état allumé, fixe et permanent.  
  
##memOff()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
memorize setpoint OFF, fixed, permanent.  
mémorise l'état éteint, fixe et permanent.  
  
##restoreSetpoint()  
_arguments_: none  
_returns_: nothing (void)  
  
_Description:  
restore memorized setpoint.  
rétablit l'état mémorisé.  