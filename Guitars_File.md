## File example
```ini
#
# Guitar Hero3 for PlayStation (R) 3
#
HID 12ba 0100
Guitar Hero3 for PlayStation (R) 3
Buttons1
128
0
Buttons2
128
0
Buttons0
128
0
Buttons3
128
0
Buttons4
128
0
PointOfViewControllers0
18000
-1
PointOfViewControllers0
0
-1
```
## Explanation
* The first 3 # are for identification in the file, the don't affect the behavior of  the program at all. It is recommended to be the same as the ProductName when debugging the guitar
* HID 12ba 0100. The presence of the word ```HID ``` is obligatory (space included)
  * 12ba = VID (VendorID)
  * 0100 = PID (ProductID)

* Guitar Hero3 for PlayStation (R) 3, This is the ProductName, you can get this value when debuging the guitar yourself

* From here the next lines work the same way, these are below in the next order
  * The Offset
  * Value when is pressed/activated
  * Default value (Unpressed button)
This means that Buttons1 is the offset, 128 the value when is pressed, 0 is the default value and then Buttons2 is the offset again and so on...
  * The list goes in this order:
    * Green
    * Red
    * Yellow
    * Blue
    * Orange
    * StrumDown
    * StrumUp