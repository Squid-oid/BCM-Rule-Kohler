# In this project we implement the system described in "The BCM rule allows a spinal cord model to learn rythmic movements" (2023) by Kohler et.al.
* Biological Cybernetics (2023) 117:275–284
* https://doi.org/10.1007/s00422-023-00970-z
* Matthias Kohler · Florian Röhrbein · Alois Knoll · Alin Albu-Schäffer · Henrik Jörntell

## We aim to learn to induce oscillation in a damped system with oscillatory properties state through the introduction of motors controlled by neurons learning through the BCM rule
The paper describes how a damped pendulum when connected to a BCM driven neuron cluster controlled motor will learn to enter periodic swinging.

Without the presence of the neurons the pendulum will thanks to the damping tend to relax into the basic state with no motion, and if driven by random noise it will not enter periodic swinging. 

Once the learning neurons are introduced with motor control, in a closed loop where the neurons observe, and learn from the motion of the pendulum while in turn driving motion through motor control they will tend to learn to induce rythmic motion in the pendulum.

The paper sees this as showing how simple neuronal structures in the body, especially the spinal cord, can learn rythmic motions, and as explaining part of how the spinal cord can learn and control motions like walking or running through simple interplay between the state of the body and the spinal neurons.

### The pendulum(s)
In the paper they utilize two mechanical models, two independent pendulums, and one double pendulum.

#### Indpendent pendulums
 Firstly the two independent pendulums following a standard model where the joint angles $\theta_i$, $i\in 1, 2$ follow the rule:

$$\frac{d^2 \theta_i}{dt^2} = -\kappa\theta_i - \beta\frac{d\theta_i}{dt} + F_i$$

, where $\kappa$ is the spring constant chosen as $1\frac{1}{s^2}$, $\beta$ represents friction and is chosen as $0.1\frac{1}{s}$ and $F_i$ is the external force applied to the joint.

#### Double Pendulum
In the double pendulum case we re-use the same indexing $\theta_1$ is the upper joint or primary joint, and $\theta_2$ the lower.

Both pendulum links have length $l=2 \mathrm{m}$ ($\mathrm{m}$ for meters), mass $m=1 \mathrm{kg}$ and a centered COM $l_c=1\mathrm{m}$. The moment of inertia of each link is chosen as $I = 1\mathrm{kgm^2}$ with friction in each joint chosen $\beta = 1\frac{1}{s}$. In this case a gravity of $g=9.81 \mathrm{m/s^2}$ is introduced.

Then the dynamics are:
$$M(\theta_1, \theta_2)\begin{pmatrix}\ddot\theta_1 \\ \ddot\theta_2\end{pmatrix} + C(\theta_1, \theta_2, \dot\theta_1, \dot\theta_2) + G(\theta_1,\theta_2) = \begin{pmatrix}F_1 \\ F_2\end{pmatrix} - \beta\begin{pmatrix}\dot\theta_1\\\dot\theta_2\end{pmatrix}$$

with mass matrix:
$$M(\theta_1, \theta_2) = \begin{pmatrix}a + 2bcos(\theta_2) & c+b~cos(\theta_2) \\ c + b~cos(\theta_2) &  c\end{pmatrix}$$

where,

$$a = 2I + ml_c^2 + 2ml^2$$
$$b = ml_cl$$
$$c = I + ml^2_c$$

letting $h=-ml_cl~sin(\theta_2)$, the Coriolis matrix is

$$C(\theta_1, \theta_2, \dot\theta_1, \dot\theta_2) = \begin{pmatrix}h\dot{\theta_2} & h(\dot\theta_1 + \dot\theta_2)\\ -h\dot\theta_1 & 0\end{pmatrix} $$

with gravity vector

$$G(\theta_1, \theta_2) = \begin{pmatrix}(ml_c + ml)g~cos(\theta_1) + ml_cg~cos(\theta_1 + \theta_2) \\ ml_cg~cos(\theta_1 + \theta_2) \end{pmatrix}$$

and to translate from $\Theta$ space to cartesisan coordinates we have the rule

$$x = cos(\theta_1) + cos(\theta_1 + \theta_2)$$
$$y = sin(\theta_1) + sin(\theta_1 + \theta_2)$$
.

### The Neurons
Each neuron model follows a time continous rule for volatage level V is:

$$\tau \frac{\mathrm{d} V}{\mathrm{d} t} = -V + (1-V)\sum\omega^+_iv^+_i + (1+V)\sum\omega_j^-v_j^-$$

where $\omega^+$ and the associated $v^+_i$ rule is used for neurons connected by positive definite weights at the given time, and $\omega^-$ likewise for neurons connected by negative weights. The $-V$ term models a leak voltage and the reason for the split rule is to limit the min and max voltage acheivable. The firing rate $v$ is related to the volatage level $V$ by $v = max(0,V)$.

### The Network
The network consists of a set of 8 fully interconnected neurons.

Each neuron additionaly sees the angle, and rate of change in the angle. To avoid any negative inputs (which are commonly seen as non biological) the neuron sees the positive joint angle / rate of change (in the range 0 to 1), and the negative joint angle (in the range of 0 to 1). So the joint variables are split into a positivness and a negativeness element. Additionaly the neurons see a random signal, uniformly sampled between 0 and 0.9 to drive exploration / initiate motion in the intial state.

The torques applied to the joints are generated from the neuron firing rates, such that 

$$F_1 = f\cdot(v_1 + v_2 - v_3 - v_4)$$
$$F_2 = f\cdot(v_5 + v_6 - v_7 - v_8)$$

, where f is a constant factor. The negative signs allow some neurons to be inhibatory / drive in the opposite direction (recall we othwerwise work exclusively with positive values between the neurons). For the two seperate neurons f is chosen to be 12, and for the double case it is chosen as 6.

 (This is a point where the paper adapts the params to tune the problem such that a problem is found, also implicitly the use of sign flipping and splitting between two pendulums could be seen as really driving the generation of periodic structures..)

#### Learning and control
For the neurons to learn an adapted version of the BCM rule was used. For each neuron with firing rate v, a learning threshold (function shape shared between neurons) $\phi$ is used. $phi$ is defined as the low-pass filtered squared firing rate, with a time constant $\tau_\phi = 500\mathrm{ms}$, 

$$\tau_{phi} \dot\phi=-\phi + v_\mathrm{out}^2$$

. Then for a connection with weight $\omega$ where a neuron with firing rate $v_\mathrm{in}$ provides input to a neuron with firing rate $v_\mathrm{in}$ the rule is:

$$t_\omega\dot\omega=v_\mathrm{out}(0.5v_\mathrm{out}-\phi)v_\mathrm{in}$$

, with $\tau_\omega = 10 \mathrm{s}$.

The neurons are intialized to zero voltage with random weights. Every second a new random external motor command is presented.

### Simulation 
In the original paper every element in the systsem shares the same integration step size of 1ms. The neurons dynamics where modeled with inverse Euler, the learning used forward Euler, the mechanical system used RK-4-5.

In my demo I use RK4/5 for every element.

### Results
While I didn't fully replicate the paper, and chose to stick to just implementing the dual pendulum dynamics and playing with the outcome, this simple testing is in line with the paper.

#### In a non learning test the neurons fail to incite any lasting motion, and get stuck producing a signal maximising force output.

<table>
  <tr>
    <td>
        <figure>
            <img src="NoLearningTheta.png">
            <figcaption>Non Learning Pendulum Angles Plotted Over Time</figcaption>
        </figure>
    </td>
  </tr>
  <tr>
    <td>
        <figure>
            <img src="NoLearningForce.png">
            <figcaption>Non Learning Pendulum Motor Signals Plotted Over Time</figcaption>
        </figure>
    </td>
  </tr>
</table>

#### And in a learning case we get a steady rythmic motion

<table>
  <tr>
    <td>
        <figure>
            <img src="LearningTheta.png">
            <figcaption>Non Learning Pendulum Angles Plotted Over Time</figcaption>
        </figure>
    </td>
  </tr>
  <tr>
    <td>
        <figure>
            <img src="LearningForce.png">
            <figcaption>Non Learning Pendulum Motor Signals Plotted Over Time</figcaption>
        </figure>
    </td>
  </tr>
</table>

### A quick note
It was very cool to see this result emerge, but as I stated above, the system is rigged in favor of rythmic motion, essentially any neuron configuration that provides feedback, or even cross talk, will push the pendulums to move rythmically. So the end goal is very easy to learn, and is the only state that produces meaningful stimuli, so it should be very easy to learn.