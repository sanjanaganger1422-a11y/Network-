```
flowchart TB

%% -------- Nodes (AON) --------
A1["1 | Dur 70<br/>ES 0 EF 70<br/>LS 0 LF 70<br/>TF 0"]
A2["2 | Dur 30<br/>ES 70 EF 100<br/>LS 210 LF 240<br/>TF 140"]
A3["3 | Dur 70<br/>ES 100 EF 170<br/>LS 240 LF 310<br/>TF 140"]
A4["4 | Dur 120<br/>ES 70 EF 190<br/>LS 70 LF 190<br/>TF 0"]
A5["5 | Dur 120<br/>ES 190 EF 310<br/>LS 190 LF 310<br/>TF 0"]
A6["6 | Dur 120<br/>ES 310 EF 430<br/>LS 310 LF 430<br/>TF 0"]
A7["7 | Dur 90<br/>ES 310 EF 400<br/>LS 585 LF 675<br/>TF 275"]
A8["8 | Dur 120<br/>ES 310 EF 430<br/>LS 310 LF 430<br/>TF 0"]
A9["9 | Dur 140<br/>ES 430 EF 570<br/>LS 430 LF 570<br/>TF 0"]
A10["10 | Dur 90<br/>ES 430 EF 520<br/>LS 585 LF 675<br/>TF 155"]
A11["11 | Dur 30<br/>ES 430 EF 460<br/>LS 645 LF 675<br/>TF 215"]
A12["12 | Dur 120<br/>ES 430 EF 550<br/>LS 555 LF 675<br/>TF 125"]
A13["13 | Dur 75<br/>ES 570 EF 645<br/>LS 570 LF 645<br/>TF 0"]
A14["14 | Dur 30<br/>ES 645 EF 675<br/>LS 645 LF 675<br/>TF 0"]
A15["15 | Dur 90<br/>ES 310 EF 400<br/>LS 315 LF 405<br/>TF 5"]
A16["16 | Dur 180<br/>ES 400 EF 580<br/>LS 405 LF 585<br/>TF 5"]
A17["17 | Dur 90<br/>ES 400 EF 490<br/>LS 495 LF 585<br/>TF 95"]
A18["18 | Dur 90<br/>ES 580 EF 670<br/>LS 585 LF 675<br/>TF 5"]
A19["19 | Dur 20<br/>ES 675 EF 695<br/>LS 675 LF 695<br/>TF 0"]
A20["20 | Dur 21<br/>ES 695 EF 716<br/>LS 695 LF 716<br/>TF 0"]

%% -------- Dependencies (arrows) --------
A1 --> A2
A1 --> A4
A2 --> A3
A4 --> A5

A3 --> A6
A5 --> A6

A3 --> A7
A5 --> A7

A3 --> A8
A5 --> A8

A6 --> A9
A8 --> A9

A6 --> A10
A8 --> A10

A6 --> A11
A8 --> A11

A6 --> A12
A8 --> A12

A9 --> A13
A13 --> A14

A5 --> A15
A15 --> A16
A15 --> A17
A16 --> A18
A17 --> A18

A7 --> A19
A10 --> A19
A11 --> A19
A12 --> A19
A14 --> A19
A18 --> A19

A19 --> A20

%% -------- Styling --------
classDef crit stroke:#d00,stroke-width:3px,fill:#fff;
class A1,A4,A5,A6,A8,A9,A13,A14,A19,A20 crit;
```
# Network-
