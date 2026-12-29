Project: Digital Controller Testbench

Module Name: digital_controller

Description:
This project tests a digital controller using Verilog.

Logic:
Output = (~reset) & enable & input_a & input_b

Testbench:
The testbench applies 16 input combinations and displays the observed output.

Expected Result:
Output should be 1 only when reset=0, enable=1, input_a=1, and input_b=1.
For all other combinations, output should be 0.

Tool Used:
Xilinx Vivado

Test Data:
Synthetic practice data.