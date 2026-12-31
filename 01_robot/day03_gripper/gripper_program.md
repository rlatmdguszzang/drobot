# Gripper program

## CUP_GRIP_2

 #0: Grasp
 Input -> DI: 10, Output -> RG2-0 Width 80mm, 10N, DO: 10
 #1: Release
 Input -> DI: 01, Output -> RG2-0 Width 100mm, 10N, DO: 01

## Grip_2

 #0: Grasp
 Input -> DI: 10 & RS2-0 Width >= 44mm, Output -> RG2-0 Width 80mm, 15N, DO: 10
 #1: Release
 Input -> DI: 01 & RG2-0 Width <= 44mm, Output -> RG2-0 Width 100mm, 15N, DO: 01



bit: 0/1 2가지, off/on

##  Grip_All_2

 #00: Release

 Input -> DI: 00, Output -> RG2-0 Width 110mm, 15N, DO: 00

 #01: Cup Grasp

 Input -> DI: 01, Output -> RG2-0 Width 80mm, 10N, DO: 01

 #10: Block Grasp

 Input -> DI: 10, Output -> RG2-0 Width 42mm, 15N, DO: 10

 #11: Board Marker Grasp

 Input -> DI: 11, Output -> RG2-0 Width 24mm, 40N, DO: 11




