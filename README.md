# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 04/12/2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Steps
New Design, set units to mm, save as Clevis.
Front-view profile sketch
Create a sketch on the Front plane, the plane where the Ø16 circle faces you.
<img width="650" height="852" alt="create sketch" src="https://github.com/user-attachments/assets/6b33cf16-a917-4b0e-81b8-7b25996d1463" />

Draw an R16 arc centred on the origin, then two tangent horizontal lines (top and bottom) running 36 to the right of the centre.
Close the profile with a vertical line at the right end, so the total length is 52.
Draw a Ø16 circle at the origin.
Extrude the body
Press E, select the outer profile only, and set the distance to 40 mm, Symmetric.
Then select the Ø16 circle and use Extrude → Cut → All to make the cross hole.
<img width="697" height="587" alt="extrude" src="https://github.com/user-attachments/assets/f4576344-0134-4a19-8b20-cd62cfd4ca63" />

Slot
Create a sketch on the top face of the body.
Draw a rectangle 18 wide, centred, starting at the rounded end and ending 41 from it. That leaves 11 to the right end.
Use Extrude → Cut → All through the 32 mm height.

Rod
Create a sketch on the right end face.
Draw a Ø18 circle at the centre of the face.
Use Extrude → Join with 32 mm outward.
Finish
<img width="740" height="212" alt="Screenshot 2026-12-01 091739" src="https://github.com/user-attachments/assets/3e3763e1-68cf-4f2a-8ea9-6c0acadd36cd" />

Set the view cube to Home and apply an appearance with A if you want one.

Drawing sheet (if required)
Go to File → New Drawing → From Design.
Add the front, top, right-side and isometric views, then the dimensions.
<img width="1143" height="672" alt="Screenshot 2026-12-06 131723" src="https://github.com/user-attachments/assets/ae3da4c3-4832-4dc1-91e2-1e5041462874" />



## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)

## OUTPUT:
<img width="971" height="690" alt="Screenshot 2026-12-06 131205" src="https://github.com/user-attachments/assets/f6b22652-2574-4669-8cc7-e51e9ef0382e" />



## RESULT:
Thus, 3D model is created from orthographic projection.
