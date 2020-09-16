Instructions: Answer the following questions:
## 1. 	Define hexadecimal notation. (2 points)

Hexadecimal notation is a number system which uses the numbers 1-9 and the letters A-F (sixteen characters in total), to represent any number. The purpose of this number system is to condense large numbers. In order to identify hexadecimal notation, you use the prefix 0x.

## 2. 	Define binary notation. (2 points)

Binary numbers represent any number using only ones and zeroes. This is also known as “base two”. Binary notation is helpful because it can be processed by a computer, with ones being in the “on” position and zeroes being in the “off” position.

## 3. 	What is ASCII? (2 points)

ASCII stands for “American Standard Code for Information Interchange”, and is used to represent letters, numbers, and characters. It is specific to the English language and has restrictions on the number of characters it can support due to it being in a 7 bit format.

## 4. 	What is EBCDIC? (2 points)

EBCDIC is the “Extended Binary Coded Decimal Interchange Code”, used 8 bit notation (256 characters as opposed to only 95 with ASCII), allowing the number of characters to have less restrictions, and supported some other languages.

## 5. 	Convert the phrase “Hello, friend!” to decimal using an ASCII table (perhaps http://www.asciitable.com/).  You can exclude the quotation marks, but remember to include the punctuation and spaces. (7 points)

72 101 108 108 111 44 32 102 114 105 101 110 100 33

*I am assuming you would like me to include spaces between the decimal values for clarity?

## 6. 	Convert the phrase “Hello, friend!” to decimal using an EBCDIC table (http://ascii-table.com/ebcdic-table.php). You can exclude the quotation marks, but remember to include the punctuation and spaces. (7 points)

200 133 147 147 150 107 64 134 153 137 133 149 132 90

## 7. 	Convert the phrase “This class is great!” to hexadecimal using an ASCII table. You can exclude the quotation marks, but remember to include the punctuation and spaces. (10 points)

0x54 68 69 73 20 99 6C 61 73 73 20 69 73 20 67 72 65 61 74 21

*Since I used spaces to separate the characters, I only put the prefix 0x to denote hexadecimal notation in front of the first value.

## 8. 	Convert the hexadecimal number “ff” to binary and decimal. (2 points)

Decimal: f=16, so ff=16+16=32; 
in binary: 
ff broken into f and f. F in binary is 10000, ff is 0b1000010000
### 
## 9. 	Convert the network mask 255.255.255.128 to hexadecimal. Ignore the dots. (4 points)

255,255,255,128/16 = 15,953,453,445.5

(.5)16 = 8

15,953,453,445/16 = 997,090,840.312

(.312)16 = 5

997,090,840/16 = 62,318,177.5

(.5)16 = 8

62,318,177/16 = 3,894,886.0625

(.0625)16 = 1

3,894,886/16 = 243,430.375

(.375)16 = 6

243,430/16 = 15,214.375

(.375)16 = 6

15,214/16 = 950.875

(.875)16 = 14 or E

950/16 = 59.375

(.375)16 = 6

59/16 = 3.6875

(.6875)16 = 11 or B

3/16 = 0.1875

(.1875)16 = 3

Work backwards up the list of calculations, using the remainder in Hexadecimal format:

0x3B6E661858

## 10.  Convert the binary number 00101101 to decimal and hexadecimal. (2 points)

00101101 is 0010 1101 ->  0010 = 2, 1101 = 13, 2 + 13 = 15 (decimal); 
15 (decimal) = 0xF (hexadecimal)

## 11.  Using Device Manager (Windows) or System Info (Mac), find an example of where a hexadecimal number is represented.  Explain what you found. (2 points)

In the Firmware I found an example of hexadecimal notation. By going into Firmware, System Firmware, then the “events” tab, I looked through “Information” and found that the “Driver Rank” had a value with the prefix 0x. Here is a screenshot of the device manager and where I found the value. This value represents how well the driver matches the device it is in.

Research Reference:
[How Windows Ranks Drivers](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/how-setup-ranks-drivers--windows-vista-and-later-#:~:text=Windows%20assigns%20a%20rank%20to,driver%20is%20for%20the%20device.) 
 
## 12.  What is your major? (If you haven’t declared a major yet, what do you plan to major in?) (1 point)

I am majoring in Cyber Security and Computer Networking.

## 13.  Find an example of how data conversion or its representation apply to your career field. (For example, explain how hex is relevant to forensics, game programming, CSI or Cybersecurity.)  Provide the reference to where you found the information. This should just be a short summary, around 500 words. (4 points)

Cybersecurity focuses on the protection of data and information. There are many different threats to the security of both businesses and individuals online, and in order to protect people, security systems need to outsmart anyone who may try to damage or infiltrate your online information. This is especially important in the context of finances and politics, as these are common targets for hackers and others, as they lead to either control of information or valuable assets/currency. This makes online data extremely valuable and requires methods of protecting it. An example used in these articles was data encryption, and a rough definition of how data is transferred safely. Data encryption relies on algorithms that are generated by a computer to scramble or otherwise make information unintelligible while it is being sent or transferred. In order to create this program a number of complex processes come into play, and using notation such as hexadecimal allows these processes to be written in a shorter format, making the job of the person encrypting the data easier without compromising the integrity of the protection system. 
Hexadecimal notation is also used throughout computers and their basic processes, as exemplified in question 11. A person working in the Cyber Security field needs to understand how number systems and data conversion works, so that they have a better understanding of how the computer works. It is also essential to understand these concepts, because it is common for hackers to make small adjustments in lines of code, and using a different number system may be something that is easy to overlook, even though it may cause damage or affect the actual users access. Another possible example are URL’s. URL’s are something that are commonplace when using technology, and are condensed using hexadecimal notation so that the address isn’t a mile long. A common example of social engineering is someone creating a web site that is very similar to a legitimate page, but the URL has a slightly different address. This may cause someone to accidentally enter the site as a result of a spelling error or simply clicking a link which looks correct at first glance. Then they provide information to someone such as a password or other sensitive data which can then be used by the antagonist for financial gain, whether it be through ransomware or just direct access to a bank account. Examples similar to these are everyday issues which a person working in the field of Cyber Security may face, and they are all reliant on notation and conversion between said notation.
Conversion of data is a foundational skill in computer science majors, and it is relevant to Cyber Security majors as it is crucial that we have an in-depth understanding of the ways computers operate, how they can be protected, and how they may be vulnerable. All of these concepts rely heavily on notation such as hexadecimal because it is used to simplify the lives of those who work with computers, but it can also come with risks.

References:
[What is Cybersecurity?](https://us.norton.com/internetsecurity-malware-what-is-cybersecurity-what-you-need-to-know.html) 
[The Importance of Data Encryption in Cybersecurity](https://hakin9.org/the-importance-of-data-encryption-in-cybersecurity/)