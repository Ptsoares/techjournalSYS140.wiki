# Difference between Serial and Parallel Transmission
* Serial Transmission: Bit data is moved from one computer to another in two directions, and eight bits can be transferred at a time.
* Parallel Transmission: Involves a simultaneous movement of bits from one computer to another, over a short distance. This is supposedly faster.
## Key Differences:
- Serial is more efficient in terms of cost, transmission is one bit per one clock pulse, is comparatively slower, and is generally used for long distance communication purposes. Involves a simple circuit.
- Contrastingly, Parallel is less efficient, transmission is eight bits per one clock pulse, is comparatively faster, and is generally used for short distance communication. Involves a complicated circuit.
# Systems Architecture: Parallel and Serial Transmission
## Parallel Transmission
- There are separate lines for each bit position.
- Better data transfer rate, at a cost due to the need for more wiring.
- The parallel data transfer becomes worse with distance, that is, as it becomes too long the data is more easily misinterpreted as it arrives on different lines.
- The arrival of data at different times is called a **skew**, and it is because of this that parallel transmission is mostly short distance communication.
- An additional issue facing parallel transmission is **crosstalk**, which is when wires in close proximity cause added noise and can result in issues.
- Because of crosstalk issues, parallel transmission is commonly reserved for things which need to have good data transfer rates. Examples include the connection between the memory caches and the CPU. Another example is the system bus.
## Serial Transmission
- Consists of a signal and return wire, and the data is sent in a sequential order of bits. The data is then reconstructed on the other side. This technique does not have the same issues as parallel transmission, so it can be and normally is used for long distance transmission. Examples of where serial transmission is used include the local area network and the wide area network, in addition to telecommunication wires.
## Serial and Parallel Storage Connections
- The constant shrinking of computers and servers is causing serial transmission methods to be more widely used, because they do not take up as much space and do not create as adverse of an affect on the heat dissipating capacity of a computer and can be moved more freely.
- Technological advancements have allowed serial transmission to be faster than it used to be, and now is necessary, as longer wires are needed when it comes to communication between storage devices on large scale computers.
- Data transfer rates are now very fast (hundreds/thousands of Mb/s is possible).
- More specifically, computers have begun to use **Serial Advanced Technology Attatchments** (SATA), which is aimed at compatibility.
- In general, cables have become smaller and easier to manipulate.
## Channel Sharing
- One strategy for transmission is called **circuit switching**.
- This is an inefficient strategy as it allocates the full capacity of a channel to transmitting data even in downtime.
- It is a continuous process, and usually data transfer occurs in bursts as opposed to a continuous scenario.
- Channel sharing however, allows for a more efficient use of resources by combining the transmission of data, which works well as long as there isn't simultaneous need for high capacity data transmission.
- This approach is more efficient and more cost effective, due to the shared nature of the channel.
- The way that a single channel is shared is done through **Time-division multiplexing** (or TDM), and it breaks the data transfer capacity into pieces which can then be utilized by multiple people. A common example of TDM is **Packet switching**, which divides all messages into small pieces for transfer.
# Guiding Questions:
### Pick an I/O device (keyboard, scanner, USB thumb drive, etc.). Describe what I/O control method would be best for the device, and whether it should use character or block I/O.
- If the user was using a keyboard, the interrupt-based I/O would be the best, because it would only need to interrupt the CPU when it is actively being used, and when it is idle the CPU can direct its attention to other tasks. This should use character I/O because it would likely be using a serial port such as a USB slot and only needs to send small amounts of information at a time.
### Based on the "Difference between Serial and Parallel Transmission" table in the web link, give an example of an I/O scenario where serial transmission would be better than parallel transmission. Justify your answer.
- If you were connecting your computer to a wired printer or similar device, you would more than likely need to have a longer cable for sending information to the printer, and that would rationalize the use of a serial transmission, because it would minimize the chances of data being skewed during transmission, and the wire would be less bulky and more cost effective, of which both factors are more attractive to the average user.