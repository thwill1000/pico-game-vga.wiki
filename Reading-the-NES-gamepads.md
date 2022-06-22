_This is placeholder content awaiting validation and correction against the v1.4 PCB_

## Using pure MMBasic

```BASIC
Option Base 0
Option Default None
Option Explicit

Const LATCH_PIN% = 9 ' GP6
Const CLOCK_PIN% = 10 ' GP7
Const DATA_PIN%  = 11 ' GP 8
Const PULSE_DURATION! = 0.012 ' 12 micro-seconds

SetPin LATCH_PIN%, Dout
SetPin CLOCK_PIN%, Dout
SetPin DATA_PIN%, Din

Pin(LATCH_PIN%) = 0
Pin(CLOCK_PIN%) = 0

Dim i%, out%

Do
 Pulse LATCH_PIN%, PULSE_DURATION!
 out% = &h0

 For i% = 0 To 7
   If Not Pin(DATA_PIN%) Then out% = out% Or 2^i%
   Pulse CLOCK_PIN%, PULSE_DURATION!
 Next

 If out% <> 0 Then
   If out% And &h01 Then Print "A ";
   If out% And &h02 Then Print "B ";
   If out% And &h04 Then Print "Select ";
   If out% And &h08 Then Print "Start ";
   If out% And &h10 Then Print "Up ";
   If out% And &h20 Then Print "Down ";
   If out% And &h40 Then Print "Left ";
   If out% And &h80 Then Print "Right ";
 Else
   Print ". ";
 EndIf
Loop
```

## Using PIO
by @Volhout
```BASIC
'test for PIO SPI for 2 NES controllers
'VGApicomiteGAME board revision 1.4

'-------------------------------------- IO pin configuration ----------------------------
'pin asignment K8/sm0 K7/sm1
'data (in)     gp1    gp4
'latch (out)   gp2    gp5
'clk (out)     gp3    gp22

'reserve pins for PIO1 sm0
SetPin gp1,pio1
SetPin gp2,pio1
SetPin gp3,pio1

'reserve pins for PIO1 sm1
SetPin gp4,pio1
SetPin gp5,pio1
SetPin gp22,pio1

'power the 2 ports K8 and K7 if needed
SetPin gp14,dout
SetPin gp15,dout
Pin(gp14)=1
Pin(gp15)=1

'---------------------------------------- PIO cofiguration ------------------------------
'PIO1 execute frequency
f=100000

'pio config PIO1 sm0
s0=0                             'default with IN shift left, OUT shift left
p0=Pio(pinctrl 0,2,0,GP1,,GP2,)  'GP1=IN base, GP3+GP2=SET

'pio config PIO1 sm1
s1=2^19                           'default with IN shift left, OUT shift right
p1=Pio(pinctrl 1,1,1,GP4,GP22,GP5,GP22) 'GP4=IN base, GP5=SET GP22=OUT/SIDESET

'-------------------------------------- PIO program (comment) ----------------------------
'pio1 sm0 program, non optimized
'adr/instr/comment
'0 E083 'set pindir gp2+3, out
'1 E000 'set gp2+3 low
'2 E001 'gp2 high (latch pulse)
'3 E000 'gp2 low

'4 E027 'load X with value 7
'5 A0C3 'mov NULL to ISR
'6 4001 'shift 1 bit GP1 into ISR
'7 E002 'GP3 high (clock pulse)

'8 E000 'GP3 low
'9 0046 'JMP X-- to &h6
'A 8000 'push ISR
'B 0002 'jmp to &h2

'&h0C....&h0F not used

'pio1 sm1 program, non optimized
'10 E081 'set pindir GP5, out      [side 0]
'11 E000 'set GP5 low              [side 0]
'12 A0EB 'MOV null inverted to OSR [side 0]
'13 6081 'OUT 1 bit OSR to pindirs [side 0] set GP22 out

'14 E001 'gp5 high (latch pulse)   [side 0]
'15 E000 'gp5 low                  [side 0]
'16 E027 'load X with value 7      [side 0]
'17 A0C3 'mov NULL to ISR          [side 0]

'18 4001 'shift 1 bit GP4 into ISR [side 0]
'19 1058 'JMP X-- to &h18          [side 1] this is the clock pulse GP22
'1A 8000 'push ISR                 [side 0]
'1B 0014 'jmp to &h14              [side 0]

'&h1C...&h1F not used
'----------------------------- END PIO program (comment) ---------------------------

'pio1 program in data statements
Data &hE000E001E000E083,&hE0024001A0C3E027,&h000280000046E000,0
Data &h6081A0EBE000E081,&hA0C3E027E000E001,&h0014800010584001,0

'read the program from data statements into an array
Dim a%(7):For i=0 To 7:Read a%(i):Next i

'program and start the PIO1 state machines
PIO program 1,a%()      'program PIO1
PIO init machine 1,0,f,p0,,s0,0       'init sm0 from address &h00
PIO init machine 1,1,f,p1,,s1,&h10    'init sm1 from address &h10
PIO start 1,0                         'start PIO1 sm0
PIO start 1,1                         'start PIO1 sm1

'------------------------------ MAIN level ----------------------------------------
Print "running"
h%=0

'read the FIFO's that contain the NES controller keys
Do
PIO read 1,0,1,h% 'read from FIFO sm0
Print Hex$(255-h%), 'print value
PIO read 1,1,1,h% 'read from FIFO sm1
Print Hex$(255-h%) 'print value
Pause 100
Loop While Inkey$=""

End
```