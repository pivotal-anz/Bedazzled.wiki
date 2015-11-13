The objective of this application as follows;
* to recreate the Quote functionality in another language (Python) - polyglot
* to demonstrate stress testing of a small part of the trader app.  

This app fetches the quote from the information provider as requested the first time and stores it.  it then returns the quote string in all subsequent requests.  Each request also triggers the square root calculation of a sequence of numbers in order to simulate a CPU intensive workload.  This way the Field Engineer can clearly demonstrate the CPU workload being spread across multiple Application Instances.

Please see the Wiki page "Simulate-live-load" for an explanation on how to run the load simulation.

https://github.com/pivotal-anz/Bedazzled/wiki/Simulate-live-load