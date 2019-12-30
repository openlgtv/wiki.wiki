## Overview

The following little code snippet is a C implementation of the [NEC IR
protocol](http://www.sbprojects.com/knowledge/ir/nec.htm) (the IR
protocol used by LG in their TVs) for a generic microcontroller. It can
be used for e.g. sending the EZ-ADJUST and IN-START service menu remote
codes to an LG TV.

This implementation was originally made for an Atmel ATtiny2313 based
board with eight LEDs and two push-buttons. But with some simple
modifications, the code should be easily portable to almost any
microcontroller-type device - even the tiniest ones - given there is a
single LED you can flash, and given that you have a way of generating
accurate delays in the microseconds range. (Note: An IR LED is not a
necessity\! An ordinary red LED will do but the range will be fairly
limited.)

Getting a suitable microcontroller, a programmer for one, and a circuit
board design with a LED on it is left as an exercise for the reader. ;)

The code was originally developed using [AVR
Studio](http://www.atmel.com/microsite/avr_studio_5/default.asp) and
[WinAVR](http://winavr.sourceforge.net/). It is licensed under the MIT
license. Feel free to do whatever you like with it. I called it
"lgremote" but maybe you will want to call it something else.

## Source Code

`  `
`// ====================================================================`
`// "NEC protocol" IR Remote implementation for the Atmel ATtiny2313`
`// microcontroller. Implemented for a board with 8 red LEDs and two`
`// momentary push buttons but only really requires a single LED if`
`// you reduce the code down to its core. `
`// --------------------------------------------------------------------`
`// This one should be pretty easily portable to other microcontrollers `
`// or similar low-end, singletasking systems. You need to have some `
`// means of getting accurate delays in the microseconds range, though.`
`// ====================================================================`
`//`
`// Copyright (c) 2011 Jukka Aho <jukka.aho@iki.fi>`
`//`
`// Permission is hereby granted, free of charge, to any person `
`// obtaining a  copy of this software and associated documentation `
`// files (the "Software"), to deal in the Software without restriction,`
`// including without limitation the rights to use, copy, modify, merge,`
`// publish, distribute, sublicense, and/or sell copies of the Software,`
`// and to permit persons to whom the Software is furnished to do so,`
`// subject to the following conditions:`
`// `
`// The above copyright notice and this permission notice shall be `
`// included in all copies or substantial portions of the Software.`
`// `
`// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, `
`// EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF `
`// MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. `
`// IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY `
`// CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, `
`// TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE `
`// SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.`
`  `
`// The number in the F_CPU macro needs to match your Atmel microcontroller `
`// CPU clock in Hz. If it doesn't, the delay functions in delay.h will not `
`// work properly and you will not get proper timing. I'm using a 10 MHz `
`// crystal on the ATtiny2313, hence 10000000UL.`
`  `
`#define F_CPU 10000000UL `
`  `
`#include <inttypes.h>`
`#include <avr\io.h>`
`#include <util\delay.h>`
`  `
`// On the ATtiny2313 board I used (kudos to my little brother for soldering`
`// it together and lending it to me in the first place!) there is a straight `
`// row of 8 red LEDs, looking like this:`
`//`
`//                            o o o o o o o o`
`//                            7 6 5 4 3 2 1 0`
`//`
`// Each LED is connected to the I/O lines of the port "B", which is `
`// represented on the CPU side as an 8-bit, 8-line GPIO register. `
`// The register is called - not too unsurprisingly - PORTB. The `
`// individual bits of this register directly control whether the`
`// individual LEDs are lit or not. `
`// `
`// The row of LEDs serves dual purposes in this implementation: `
`// `
`//  1) The LEDs are used as indicator lights for displaying the `
`//     currently selected, "active" IR command to the user. (The `
`//     user can cycle through a small set of predefined, hardcoded `
`//     IR commands with one push-button, then transmit the selected `
`//     IR command with a press of another button.)`
`//`
`//  2) The LEDs are also used as "IR" LEDs: for blinking/flashing `
`//     out the IR code when the user press the "transmit" button.`
`//`
`// The latter part works because red LEDs, when lit, will also emit`
`// some energy in the IR part of the spectrum: not much, but enough `
`// to control the TV from close distance. You just need to bring the `
`// LEDs as near to the IR eye of the TV as possible (5...15 cm would`
`// appear to be near enough.)`
`//`
`// You may naturally want to use a genuine IR LED - that would give `
`// you more range, at least. And even a single red LED would do for `
`// transmitting IR codes - you don't need 8 of them! But since the `
`// board I used was already populated with 8 red LEDs and they `
`// handily doubled as both IR transmitters and indicator lights`
`// for my purposes, I simply used the setup "as is".`
`// `
`// Here's a function-like macro for setting the bits of the PORTB `
`// register: in other words, the state of the indicator LEDs:`
`  `
`#define set_portb(value) (PORTB = value)`
`  `
`// For quick porting, you can replace this with an actual function or`
`// another macro definition which deals with the indicator lights in`
`// a different way. Or if you don't use or need indicator LEDs at all, `
`// simply redefine set_portb() as a no-op operation, such as a mere`
`// semicolon. Note that the state of PORTB is defined in inverse `
`// logic: 0 = on, 1 = off.`
`  `
`// As for blinking out the IR commands, we actually set _all_ the `
`// eight LEDs on and off "in unison":`
`  `
`#define set_ir_led_on()  set_portb(0x00) `
`#define set_ir_led_off() set_portb(0xFF)`
`  `
`// Similarly, if you do not use this dual-purpose LED approach but `
`// have a separate IR LED for blinking the code out, redefining `
`// the macros set_ir_led_on() and set_ir_led_off() to something `
`// sensible for your architecture would do the trick there.`
`  `
`// The board I used has two push-buttons (momentary switches) for user `
`// input. From here on, I shall call these the "SELECT" and "TRANSMIT"`
`// buttons. They could look like this:`
`//`
`//                           [o] SELECT`
`//`
`//                           [o] TRANSMIT`
`// `
`// In this implementation, we predefine 8 hardcoded IR command codes.`
`// These are stored in the flash memory our "remote" and the user can`
`// select which one he will transmit to the TV. (Why 8 and not 3 or 12?`
`// Just because eight commands nicely matches the number of indicator `
`// LEDs on the board I used - there is no other reason.)`
`//`
`// The user can cycle from one available IR command to the next by `
`// a push of the "SELECT" button. A push of the "SELECT" button does `
`// not _transmit_ the IR command; it just cycles through the available `
`// commands, lighting up the corresponding indicator LED. `
`//`
`// When the user actually wants to transmit the selected ("active") IR `
`// command, he presses the "TRANSMIT" push-button. This will then cause `
`// the command code to be blinked out.`
`  `
`// In this hardware implementation, the "SELECT" and the "TRANSMIT" `
`// buttons are connected to the input lines on the ATtiny2313 GPIO `
`// port "D". The state of the "SELECT" button is readable in the bit 2 `
`// of the PIND register. The "TRANSMIT" button is the bit 3,`
`// respectively. Inverse logic applies here as well: the state of the`
`// button bit is 0 when depressed. Here are the two helper functions `
`// which will be used for testing the button states later on:`
`  `
`uint8_t get_select_button_state() {`
`    return ~PIND & (1 << 2);`
`}`
`  `
`uint8_t get_transmit_button_state() {`
`    return ~PIND & (1 << 3);`
`}`
`  `
`// So much for the hardware configuration. Now onto the IR protocol. `
`// This IR Remote implementation was created primarily for the purpose`
`// of getting into the service menus of LG TVs.`
`//`
`// LG uses the so-called NEC IR protocol. This protocol basically `
`// transmits a device address byte followed by a bit-inverted `
`// "checksum" and then a command byte followed by another bit-inverted `
`// "checksum". That's about it: four bytes in all.`
`//`
`// The TVs manufactured by LG respond to the device address 0x04. The `
`// IR command codes we are most interested in are 0xFB ("IN-START") `
`// and 0xFF ("EZ_ADJUST") - each of which opens a different kind of `
`// service menu on an LG TV.`
`  `
`#define NEC_IR_ADDRESS_LG_TV 0x04`
`  `
`// The actual remote key command codes we implement here are as`
`// follows. (Of course, I don't really _need_ any other than IN_START`
`// and EZ_ADJUST, but the others were nice for initial testing.)`
`  `
`#define IRKEY_CHANNEL_PLUS  0x00`
`#define IRKEY_CHANNEL_MINUS 0x01`
`#define IRKEY_VOLUME_PLUS   0x02`
`#define IRKEY_VOLUME_MINUS  0x03`
`#define IRKEY_MUTE          0x09`
`#define IRKEY_Q_MENU        0x45`
`#define IRKEY_IN_START      0xFB`
`#define IRKEY_EZ_ADJUST     0xFF`
`  `
`// The following array defines the order in which the command codes `
`// cycle when browsing them by the "SELECT" button. If you do not `
`// need this kind of selection mechanism, feel free to simplify it `
`// as you see fit.`
`  `
`uint8_t ir_commands[8] = {`
`    IRKEY_CHANNEL_PLUS, `
`    IRKEY_CHANNEL_MINUS, `
`    IRKEY_VOLUME_PLUS, `
`    IRKEY_VOLUME_MINUS,`
`    IRKEY_MUTE,`
`    IRKEY_Q_MENU,`
`    IRKEY_IN_START,`
`    IRKEY_EZ_ADJUST`
`};`
`  `
`// Since the ATtiny2313 microcontroller only has 2K of flash and `
`// 128 bytes of SRAM, using a ready-made IR library would `
`// probably have been out of the question. I just decided to `
`// implement the NEC protocol on my own. I found an excellent `
`// description of it on this page by San Bergmans:`
`//`
`// <http://www.sbprojects.com/knowledge/ir/nec.htm>`
`//`
`// The carrier frequency for the NEC IR protocol is 38000 Hz. One `
`// carrier pulse cycle takes 1/38000th of a second. According to `
`// the page linked above, the recommended carrier/duty cycle for `
`// this protocol is either 1/4 or 1/3.`
`//`
`// Let's figure out what that means in microseconds:`
`// `
`// 1/4 cycles takes 1/38000 * 1/4 seconds = 1/152000th of a second.`
`//`
`// 1/152000 seconds =  6 11/19 microseconds (=~ 6.58 microseconds)`
`// 3/152000 seconds = 19 14/19 microseconds (=~ 19.74 microseconds)`
`// 4/152000 seconds = 26  6/19 microseconds (=~ 26.32 microseconds)`
`//`
`// 1/3 cycles takes 1/38000 * 1/3 seconds = 1/114000th of a second.`
`//`
`// 1/114000 seconds =  8 44/57 microseconds (=~ 8.77 microseconds)`
`// 2/114000 seconds = 17 31/57 microseconds (=~ 17.54 microseconds)`
`// 3/114000 seconds = 26  6/19 microseconds (=~ 26.32 microseconds)`
`//`
`// Through some experimenting, I found out the 1/4 duty cycle works `
`// noticeably better and appears to give a longer range than the 1/3 `
`// duty cycle - at least on my TV and with my LEDs. However, I present`
`// both timings here in case you want to try them out with your IR `
`// emitter and TV - maybe they behave differently.`
`  `
`#define DUTY_CYCLE_1_4`
`  `
`#ifdef DUTY_CYCLE_1_4 // 1:4 duty cycle`
`#define NEC_IR_CARRIER_CYCLE_DURATION_HIGH      6.58`
`#define NEC_IR_CARRIER_CYCLE_DURATION_LOW      19.74`
`#define NEC_IR_CARRIER_CYCLE_DURATION_TOTAL    26.32`
`#endif`
`  `
`#ifdef DUTY_CYCLE_1_3 // 1:3 duty cycle`
`#define NEC_IR_CARRIER_CYCLE_DURATION_HIGH      8.77`
`#define NEC_IR_CARRIER_CYCLE_DURATION_LOW      17.55 // OK, I just rounded up this one to keep the timebase sane!`
`#define NEC_IR_CARRIER_CYCLE_DURATION_TOTAL    26.32`
`#endif`
`  `
`// The following is an enumeration and definition of the four different`
`// types of mark/space codes (pulse types) found in the NEC IR protocol.`
`// The first value is an index number, the two other values are mark and `
`// space length in microseconds. `
`//`
`// We want to use these as literal constants so as not to mess up the `
`// delay loops even on slower processors. Also, the delay.h routines `
`// cannot be called with variables, only with constants.`
`  `
`#define NEC_IR_LOGICAL_0                          0`
`#define NEC_IR_LOGICAL_0_MARK_DURATION          560`
`#define NEC_IR_LOGICAL_0_SPACE_DURATION         560`
`  `
`#define NEC_IR_LOGICAL_1                          1`
`#define NEC_IR_LOGICAL_1_MARK_DURATION          560`
`#define NEC_IR_LOGICAL_1_SPACE_DURATION        1690`
`  `
`#define NEC_IR_AGC_CALIBRATION                    2`
`#define NEC_IR_AGC_CALIBRATION_MARK_DURATION   9000`
`#define NEC_IR_AGC_CALIBRATION_SPACE_DURATION  4500`
`  `
`#define NEC_IR_END                                3`
`#define NEC_IR_END_MARK_DURATION                560`
`#define NEC_IR_END_SPACE_DURATION              4708`
`  `
`// The following function blinks a specific pulse type, as defined `
`// above. Some nasty hardcoded values in there, but I hope this helps `
`// maintain accuracy with slower CPU speeds. Of course we could have`
`// used the fancier timing and pulse generator features of the chip,`
`// but this was a quick busy-loop hack for getting into the service`
`// menu anyway. And maybe this simplistic approach wil help porting `
`// the same code to other platforms if needed.`
`  `
`void transmit_nec_ir_pulse(uint8_t pulse_type_id) {`
`  `
`    // Generate the 38 kHz carrier for the duration of the "mark" time`
`  `
`    uint16_t num_cycles;`
`  `
`    if( pulse_type_id == NEC_IR_AGC_CALIBRATION )`
`        num_cycles = `
`            (NEC_IR_AGC_CALIBRATION_MARK_DURATION`
`            / NEC_IR_CARRIER_CYCLE_DURATION_TOTAL);`
`    else`
`        // All other pulse types share an identical 560 us "mark" `
`        // duration `
`        num_cycles = `
`            (NEC_IR_LOGICAL_0_MARK_DURATION`
`            / NEC_IR_CARRIER_CYCLE_DURATION_TOTAL);`
`    `
`    // Blinking now!`
`    for( uint16_t i = 0; i < num_cycles; i++) {`
`        set_ir_led_on();`
`        _delay_us(NEC_IR_CARRIER_CYCLE_DURATION_HIGH);`
`        set_ir_led_off();`
`        _delay_us(NEC_IR_CARRIER_CYCLE_DURATION_LOW);`
`    }`
`  `
`    // Wait for the duration of "space" for the given pulse. These `
`    // delays are hardcoded and split into a couple of separate calls `
`    // in the hopes they will remain accurate at least in the range `
`    // of 1...20 MHz CPU speed. See delay.h for details about the `
`    // allowed (accurate) delay ranges for different Atmel CPU speeds.`
`  `
`    switch( pulse_type_id ) {`
`    `
`        case NEC_IR_LOGICAL_0:`
`            // 560 us`
`            _delay_ms(0.5);`
`            _delay_us(30);`
`            _delay_us(30);`
`            break;`
`        case NEC_IR_LOGICAL_1:`
`            // 1690 us`
`            _delay_ms(1.6);`
`            _delay_us(30);`
`            _delay_us(30);`
`            _delay_us(30);`
`            break;`
`        case NEC_IR_END:`
`            // 4708 us`
`            _delay_ms(4.7);`
`            _delay_us(8);`
`            break;`
`        case NEC_IR_AGC_CALIBRATION:`
`            // 4500 us`
`            _delay_ms(4.5);`
`            break;`
`    }`
`  `
`}`
`  `
`void transmit_nec_ir_command(uint8_t address, uint8_t command) {`
`  `
`    uint8_t i, j, value;`
`    uint8_t bytes[4] = {address, ~address, command, ~command};`
`  `
`    transmit_nec_ir_pulse(NEC_IR_AGC_CALIBRATION);`
`    `
`    for( i = 0; i < 4; i++ ) {`
`    `
`        value = bytes[i]; `
`    `
`        for( j = 0; j < 8; j++ ) {`
`    `
`            if( value & (1<<j) ) `
`                transmit_nec_ir_pulse(NEC_IR_LOGICAL_1);`
`            else `
`                transmit_nec_ir_pulse(NEC_IR_LOGICAL_0);`
`            `
`        }`
`    }`
`  `
`    transmit_nec_ir_pulse(NEC_IR_END);`
`}`
`  `
`  `
`void illuminate_led(uint8_t n) {`
`    set_portb(~(128>>n));`
`}`
`  `
`void switch_leds_off() {`
`    set_portb(0xFF);`
`}`
`  `
`// This function samples the button state eight times to prevent noisy `
`// buttons or shaky fingers from triggering the button function multiple `
`// times with (seemingly) a single push of the button.`
`  `
`uint8_t sample_if_button_depressed( uint8_t (*get_button_state)() ) {`
`  `
`    uint8_t samples = 0;`
`    uint8_t i;`
`  `
`    for(i=0; i<8; i++) {`
`        if ((*get_button_state)())`
`            samples |= (1<<i);`
`        _delay_ms(2);`
`    }`
`    return samples;`
`}`
`  `
`int main() {`
`  `
`    // Switch port B LEDs off and their GPIO lines into output mode.`
`    PORTB = 0xFF;   `
`    DDRB  = 0xFF;`
`  `
`    // Set port D pull-up resistors "on" for reading the buttons and `
`    // switch the GPIO lines into input mode.`
`    PORTD = 0x3F;`
`    DDRD  = 0x00;`
`  `
`    // Let's get rocking!`
`  `
`    uint8_t active_ir_command_idx = 0;`
`    illuminate_led(active_ir_command_idx);`
`    `
`    while(1)`
`    {`
`        if( sample_if_button_depressed( &get_select_button_state) )`
`        {`
`            active_ir_command_idx++;`
`            if(active_ir_command_idx > 7) active_ir_command_idx = 0;`
`            illuminate_led(active_ir_command_idx);`
`            while( sample_if_button_depressed( &get_select_button_state) );`
`        }`
`  `
`        if( sample_if_button_depressed( &get_transmit_button_state) )`
`        {`
`            // The magic happens here:`
`            transmit_nec_ir_command(`
`                NEC_IR_ADDRESS_LG_TV, `
`                ir_commands[active_ir_command_idx]`
`            );`
`            _delay_ms(10);`
`            illuminate_led(active_ir_command_idx);`
`            while( sample_if_button_depressed( &get_transmit_button_state) );`
`        }`
`    }`
`}`