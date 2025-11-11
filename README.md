# RL78_F13_PWM_120K_TSSOP20v2_TSSOP20v2
RL78_F13_PWM_120K_TSSOP20v2_TSSOP20v2

udpate @ 2025/11/10

1. revise project P/N to R5F10A6ELSP ( TSSOP20 )

2. initial P15/P16 for UART debug message

3. initial below for PWM output

	- P30/TO01 , PWM 52.2K
	
	- P125/TO03 , PWM 53.4K
	
	- P14/TO06 , PWM 77.7K
	
	- P120/TRDIOD0 , PWM 78.9K
	
	- P17/TRDIOB1 , PWM 120K

4. after generate code , need to manually add register as blow  (LEFT : R5F10BMGCKFB/LQFP80 , RIGHT: R5F10A6ELSP/TSSOP20)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/compare.jpg)

```c
    /* Set TRDIOD0 pin */
	PMC12 &= 0xFEU;
```


```c
    /* Set TO03 pin */
	PMC12 &= 0xDFU;
```


5. below is scope capture , 

initial P30/TO01 for PWM output (52.2K , 50%)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/LA_PWM_52_2K.jpg)


initial P125/TO03 for PWM output (53.4K , 50%)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/LA_PWM_53_4K.jpg)


initial P14/TO06 for PWM output (77.7K , 50%)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/LA_PWM_77_7K.jpg)


initial P120/TRDIOD0 for PWM output (78.9K , 50%)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/LA_PWM_78_9K.jpg)


initial P17/TRDIOB1 for PWM output (120K , 50%)

![image](https://github.com/released/RL78_F13_PWM_120K_TSSOP20v2/blob/main/LA_PWM_120K.jpg)

