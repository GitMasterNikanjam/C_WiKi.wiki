The Reference of this page is: https://x-engineer.org/discretizing-transfer-function/

----------------------------------------

Discretization is the process through which a continuous system (function/equation) is converted into a discrete system (function/equation). In engineering applications we use computers and microcontrollers to carry out computing and control tasks. These machines need discretized mathematical models of the control functions, which are suitable for numerical implementation and evaluation.    

Every time a continuous system is discretized, there will be some level of discretization error. This happens because the discretized model is an approximation of the continuous model.    

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/d9025196-c869-4116-9d5e-f4cca34c6e1b)

In the Control System domain, through discretization, a transfer function H(s) is converted from the s-domain (Laplace) into the z-domain (discrete) transfer function H(z).   

There are several techniques (methods) for **transfer function discretization**, the most common being:       

- Forward Euler (difference) discretization   
- Backward Euler (difference) discretization   
- Trapezoidal (Tustin) discretization   
As discretization example we are going to use the [transfer function](https://x-engineer.org/graduate-engineering/signals-systems/control-systems/find-transfer-function-system/) of a first order system (also known as a [low-pass filter](https://x-engineer.org/graduate-engineering/signals-systems/signal-processing/what-is-a-low-pass-filter-used-for/)):

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/b4cca5de-50e3-4d33-aac8-4e74fe174cc4)

where Tc [s] is the time constant of the system.    

We can implement the first order system transfer function in an Xcos block diagram and plot its response to a step input.    

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/d1cd4822-e880-462d-97a0-1f4f12dd60ec)

This step input response is going to be used as a comparison baseline with the discretized systems.

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/a0fa2392-8886-41cf-ade5-710803f607c9)

Using the discretization methods above, we are going to convert the transfer function of the first order system H(s) from continuous time domain (s) to discrete time domain (z).  

# Forward Euler (difference) discretization  

In the forward Euler discretization method, the variable s is replaced with:  

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/61cb6df7-4d23-4276-bfa0-a2fcd4cb134c)

where Ts [s] is the sampling time. The lower the value of the sampling time, the lower the discretization (quantization) error.

Replacing (2) in (1) and doing the several transformations and simplifications, we get (3):   

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/ca0a417d-72c5-44a2-9df4-1eb1842aefd6)

We know that any transfer function of a system is defined as the ratio between the output and the input:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/02a3e26e-f2c9-438d-8ed3-fea6e50fd51a)

Replacing (4) in (3) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/8d295aec-f68c-4f63-b73c-2a7e61e6caec)

Multiplying the left and right members of the equation (5) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/d8d90d85-9f5c-43bb-9c9e-e74e15b7d547)

Next, we are making the following substitutions:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/cfebe0cb-6d9a-42d7-9e40-673d927da1d9)

where [k] is the calculation step. Rearranging the terms, gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/65ee86d0-67e0-4ca7-ac17-c82bc980f184)

which gives the expression of the output y[k] as:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/2213a665-a00b-4769-a385-eb5f6a515509)

As you can see, the discretized version (forward Euler) of the first order system is made up entirely of algebraic operations. This allows the equation to be encoded into programming languages (like C, C++) and run on [microcontrollers](https://x-engineer.org/graduate-engineering/embedded-systems/microcontrollers/easy-guide-to-microcontrollers/).

The [k] values represent the values at the current calculation step and the [k-1] values represent the values at the previous calculation step. For example u[k-1] is the value of the input signal at the previous calculation step and y[k-1] is the value of the output at previous calculation step.

To verify if the discretized function gives the same output for a step response as the continuous version (equation (1)), we are going to implement equation (8) in Xcos as a block diagram.

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/69a4d131-6682-4969-b44f-c508e3f25c74)

# Backward Euler (difference) discretization

In the backward Euler discretization method, the variable s is replaced with:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/22e9c8c3-bcdb-4a86-aebe-5d0683bf0597)

where Ts [s] is the sampling time.

Replacing (9) in (1) and doing the several transformations and simplifications, we get:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/ec4e0af8-be88-4388-81d6-2e65b25d001c)

We know that any transfer function of a system is defined as the ratio between the output and the input:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/d5bc7e10-ec27-4a51-8d7f-619b9e0c5571)

Replacing (11) in (10) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/628cd437-9a87-48ee-8ed7-f313bcc11611)

Multiplying the left and right members of the equation (12) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/dcaefd77-3b1d-44f3-86d6-8424f97f2afd)

Next, we are making the following substitutions:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/c577cd43-68ba-4022-b0e4-2ab2cb9647bb)

and rearranging the terms, gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/2403496a-1185-4829-9812-4f3cbddc595e)

which gives the expression of the output y[k] as:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/a318a81d-ce5e-4a86-9186-d087ca85cfc6)

To verify if the discretized function gives the same output for a step response as the continuous version (equation (1)), we are going to implement equation (15) in Xcos as a block diagram.

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/62cf8616-29fd-45a3-b2a8-5f77d0a09168)

# Trapezoidal (Tustin) discretization

In the backward Euler discretization method, the variable s is replaced with:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/7a089a24-aa55-4166-82b1-edce2ef132a4)

where Ts [s] is the sampling time.

Replacing (16) in (1) and doing the several transformations and simplifications, we get (17):

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/7485cb05-6fe3-4cf6-981c-bef080390746)

We know that any transfer function of a system is defined as the ratio between the output and the input:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/13ff9e83-1a4f-4e0a-9689-b9ebb764d76b)

Replacing (18) in (17) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/42da35d4-7bb3-444f-8d18-d1193e5c18bb)

Multiplying the left and right members of the equation (19) gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/d2e3f6ca-6c65-4a2e-803a-edfa4186f375)

Next, we are making the following substitutions:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/fb5547a9-d4cd-4971-902a-c9cb4664ae98)

and rearranging the terms, gives:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/5c46e120-bab8-4d3e-b8f3-07766867b7c0)

which gives the expression of the output y[t] as:

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/6fab0bcd-aba0-476f-afd0-4277d8dc1d62)

To verify if the discretized function gives the same output for a step response as the continuous version (equation (1)), we are going to implement equation (22) in Xcos as a block diagram. 

![image](https://github.com/GitMasterNikanjam/C_utility/assets/19185155/cdb8bdc6-38f2-40f8-a7bf-52e288fd1f6a)

-----------------------------------

The same conversion methodologies can be applied to any continuous transfer function, the discretized model having the advantage that can be implemented in digital / electronic control systems.

