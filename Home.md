# The short, short introduction to lwframework

This is a very quick introduction to lwframework - no design decisions, performance comparisons, etc. Just 'how do I do it?'

lwframework is built upon lwevents, so those will be covered first. Everything (uarts, twis, clocks) uses lwevents, and the user processes should revolve around lwevents as well. In the end, lwevents end up providing a "coroutine" like experience: you have a static variable remember where you are, and post a lwevent and return every time you want to wait for something to happen.

## lwevents

A lwevent is a lightweight event. It contains a callback (to say what to do) and a "next" pointer (to build lwevents into a list).

lwevents are best used as static objects (but this isn't required), because they're _never copied_. Posting a lwevent just connects it to the list of lwevents to be dealt with. Adding a lwevent to a queue just consists of connecting up the "next" pointers correctly.

lwevents are really useful for microcontroller code because they allow the main program loop to be able to figure out whether it can go to sleep or not _really easily_: if the lwevent queues are empty, you can sleep. And that means that interrupts only have to be disabled for one compare.

'lwevent queues' are where lwevents are put to be handled the next time the queue's "process()" function is called. There are 2 lwevent queues:

* queue0 : This queue is for lwevents that could post inside an ISR. Interrupts are disabled while adding the lwevent to the queue.
* queue1 : This queue is for lwevents that cannot post inside an ISR.

Note that which queue is used can be dynamic: if the interrupt is disabled, the lwevent could be posted to queue1. If the interrupt is active, it can post it to queue0. (It is important to make sure these situations are distinct: attempting to post a lwevent to queue1 when an ISR is active that could post it to queue0 could result in lwevents becoming completely unpostable). 

## Other system components

The other major components in lwframework include:

* Clocks. Clocks allow scheduling a lwevent to post at some point in the future.
* Uarts. Uarts allow receiving/sending serial data.
* Twis. Twis allow performing I2C (Two-Wire Interface) transactions.

with more to be added in time.

## An lwframework blinking LED

This isn't the most elegant way to do a blinking LED, but it hopefully illustrates how lwframework can work.


	system_timer my_timer((lwevent_handler_t) my_timer_handler);
	void my_timer_handler(lwevent *ev) {
		static bool led_is_on = false;
		ev->clear();
		if (led_is_on == false) {
			P1OUT |= BIT6;
			clock0.add(&my_timer, clock0.ticks_per_second*1/3);
			led_is_on = true;
		} else {
			P1OUT &= ~BIT6;
			clock0.add(&my_timer, clock0.ticks_per_second*2/3);
			led_is_on = false;
		}
	}
	int main() {
		do_initialization(); // (initialize your system somehow)
		components_init();   // initialize lwframework components
		clock0.add(&my_timer, clock0.ticks_per_second); // post my_timer after 1 second
		while (1) {
			components_loop(); // execute all the lwframework processes
		}
	}

