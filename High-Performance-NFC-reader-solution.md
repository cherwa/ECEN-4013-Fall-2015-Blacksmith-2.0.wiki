CLRC663             8.41 

High Performance NFC reader solution 

Description 

 Read/write mode supporting ISO/IEC 14443A/MIFARE 

 Read/write mode supporting ISO/IEC 14443B 

 Read/write mode supporting ISO/IEC 18000-3 mode 3/ EPC Class-1 HF 

 Serial Peripheral Interface (SPI) 

 3V to 5V power Supply 

 Up to 8 free programmable input/output pins   
  
Operating Mode 

Low-Power Card Detection (LPCD) 

The low-power card detection is an energy saving mode in which the CLRC663 is not fully powered permanently. 

The LPCD works in two phases. First the standby phase is controlled by the wake-up counter (WUC), which defines the duration of the standby of the CLRC663. Second phase is the detection-phase. In this phase the values of the I and Q channel are detected and stored in the register map. (LPCD_I_Result, LPCD_Q_Result).This time period can be handled with Timer3. The value is compared with the min/max values in the registers (LPCD_IMin, LPCD_IMax; LPCD_QMin, LPCD_QMax). If it exceeds the limits, an LPCDIrq is raised. 

After the command LPCD the standby of the CLRC663 is activated, if selected. The wake-up Timer4 can activate the system after a given time. For the LPCD it is recommended to set T4AutoWakeUp and T4AutoRestart, to start the timer and then go to standby. If a card is detected the timer stops and the communication can be started. If T4AutoWakeUp is not set, the IC will not enter Standby mode in case no card is detected. 

I and Q Channels 

The reflected signal is made up of both the in-phase and quadrature (I and Q) signals 

No matter what the phase of the received signal, it will produce a signal in either the I or Q branch; in simple terms, if the received signal is a cosine and the I branch is a cosine, the output of the mixer contains a signal like cos2, which when averaged produces a value of 1/2. If the received signal is a sine (90 degrees different in phase), the result of mixing with the I channel is sin*cos, which averages to zero over one or more cycles, but the product of mixing with the Q channel is sin2, which again averages to 1/2. 

Taken from: http://www.enigmatic-consulting.com/Communications_articles/RFID/RFID_readers.html 

Timers 

Periodical trigger 

If the bit T(x)Control. T(x)AutoRestart is set and the interrupt is activated, an interrupt request will be indicated periodically after every elapsed timer period. 

