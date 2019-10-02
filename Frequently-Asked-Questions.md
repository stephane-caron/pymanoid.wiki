### Questions

- [Does Pymanoid include a forward dynamics simulator?](#does-pymanoid-include-a-forward-dynamics-simulator)
- [How can I record a video of my simulation?](#how-can-i-record-a-video-of-my-simulation)
- [The video script returns an error "width/height not divisible by 2"](#the-video-script-returns-an-error-widthheight-not-divisible-by-2)
- [How can I read ground reaction force data from my simulation?](#how-can-i-read-ground-reaction-force-data-from-my-simulation)
- [Is it possible to read joint torques during my simulation?](#is-it-possible-to-read-joint-torques-during-my-simulation)
- [Can end-effectors track a pre-defined (e.g. sinusoidal) trajectory?](#can-end-effectors-track-a-pre-defined-eg-sinusoidal-trajectory)

### Does Pymanoid include a forward dynamics simulator?

Forward dynamics need a reaction-force model, which is a deep question in rigid body dynamics (still the subject of active research). This stems from an essential "contradiction" of the model: physically, reaction forces depend on local deformations between bodies in contact, while the main assumption of rigid body dynamics is that bodies are not deformable. To overcome this, two main approaches have been explored: regularized reaction-force models (a.k.a. "jedi" physics) and non-smooth approaches. Both have pros and cons in terms of realism and numerical integration. For more details, check out the Wikipedia page on [contact dynamics](https://en.wikipedia.org/wiki/Contact_dynamics).

Pymanoid does not provide forward dynamics. The stability that is checked in simulations is a feasibility criterion called [contact stability](https://scaron.info/teaching/contact-stability.html), namely, that at each timestep there exists feasible contact forces that support the robot motion. This check is performed by the ``find_supporting_wrenches()`` function of a [ContactSet](/pymanoid/contact.py).

### How can I record a video of my simulation?

For a quick and dirty solution, you can record your whole desktop using e.g. [kazam](https://github.com/sconts/kazam). However, with this approach the video time will be your system time, potentially slowed down by all other processes
running on your machine (including `kazam` itself). 

To record a video synchronized with your simulation time, call `sim.record("filename.mp4")`. This will schedule an extra `CameraRecorder` process that takes a capture of your simulation window after each step. You can then run your simulation as usual. Once your simulation is over, call the `make_pymanoid_video.sh` script created in the current folder. It will reassemble screenshots into a properly timed video `filename.mp4`.

### The video script returns an error "width/height not divisible by 2".

Bad choice of window size ;) You will need to crop the PNG files in the `pymanoid_rec/` temporary folder. For instance, if the resolution of these files is 1918x1059, `cd` to that folder and run `mogrify -crop 1918x1058+0+0 *.png`.

### How can I read ground reaction force data from my simulation?

First, you need to schedule your robot's wrench distributor to the simulation (see for instance the [horizontal_walking.py](https://github.com/stephane-caron/pymanoid/blob/master/examples/horizontal_walking.py) example):

```python
sim.schedule(robot.wrench_distributor, log_comp_times=True)
```

Reaction wrenches for each link in contact are then stored in the attributes of that link:

```python
In [1]: robot.left_foot.wrench
Out[1]: array([-6.73440074, 16.54042313, 197.4917738, -9.4901811 , -21.72409512, 1.29245446])

In [2]: robot.left_foot.force
Out[2]: array([-6.73440074, 16.54042313, 197.4917738 ])

In [3]: robot.left_foot.moment
Out[3]: array([-9.4901811, -21.72409512, 1.29245446])
```

The ``wrench`` array is the 6D net wrench applied at the contact and given in the (local) contact frame. See the documentation of the [find supporting wrenches](https://scaron.info/doc/pymanoid/contact-stability.html#pymanoid.contact.ContactSet.find_supporting_wrenches) function for details. Note that these wrenches are computed as a [contact stability criterion](https://scaron.info/teaching/contact-stability.html), as Pymanoid itself does [not provide forward dynamics](https://github.com/stephane-caron/pymanoid/wiki/Frequently-Asked-Questions##does-pymanoid-include-a-forward-dynamics-simulator).

### Is it possible to read joint torques during my simulation?

Yes, by computing [inverse dynamics](https://scaron.info/doc/pymanoid/forward-kinematics.html#pymanoid.robot.Robot.compute_inverse_dynamics). You will need to provide a vector qdd of joint accelerations, while inverse kinematics will only give you a vector qd of joint velocities at each simulation step (stored in [robot.qd](https://scaron.info/doc/pymanoid/forward-kinematics.html#pymanoid.robot.Robot.qd)). You can take ``qdd`` as the filtered discrete derivative of this vector for instance.

### Can end-effectors track a pre-defined (e.g. sinusoidal) trajectory?

For starters, you can set the position or orientation of your end-effectors directly using the corresponding functions. Assuming for instance that you configured a left hand task in your current stance, ``stance.left_hand.set_pos([0.0, 0.5, 0.8])`` sets the position of the left hand manipulator in the world frame. From there, you can track a pre-defined trajectory by writing a small process that sets the end effector position at each simulation tick:

```python
class LeftHandSineTrajectory(pymanoid.Process):

    def __init__(self, left_hand):
        super(LeftHandSineTrajectory, self).__init__()  # mandatory for any process
        self.init_y = left_hand.y
        self.left_hand = left_hand
        self.time = 0

    def on_tick(self, sim):
        self.time += sim.dt
        self.left_hand.set_y(self.init_y + 0.1 * numpy.sin(self.time))
```

You can start or stop trajectory tracking by scheduling the corresponding process:

```python
sine = LeftHandSineTrajectory(stance.left_hand)
sim.schedule(sine)  # start tracking
sim.start()  # if not started yet
sim.unschedule(sine)  # stop tracking
```
