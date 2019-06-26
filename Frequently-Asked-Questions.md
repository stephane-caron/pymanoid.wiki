### Questions

- [Does Pymanoid include a forward dynamics simulator?](#does-pymanoid-include-a-forward-dynamics-simulator)
- [How can I record a video of my simulation?](#how-can-i-record-a-video-of-my-simulation)
- [The video script returns an error "width/height not divisible by 2"](#the-video-script-returns-an-error-widthheight-not-divisible-by-2)
- [How can I read ground reaction force data from my simulation?](#how-can-i-read-ground-reaction-force-data-from-my-simulation)
- [Is it possible to read joint torques during my simulation?](#is-it-possible-to-read-joint-torques-during-my-simulation)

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

This information is available when you compute supporting wrenches from the robot's current ``Stance`` or ``ContactSet``. If you follow the [multi\_contact\_walking.py](https://github.com/stephane-caron/pymanoid/blob/master/examples/multi_contact_walking.py) example, it will be already computed by the wrench drawer so that you can access it by:

```python
In [1]: wrench_drawer.find_supporting_wrenches(sim)
Out[1]:
[(<pymanoid.contact.Contact at 0x7f445df618d0>,
  array([-1.50492126e+00,   1.73031405e+01,   3.33661876e+01,
         -1.73530054e-02,  -1.01229542e+00,  -1.74638823e+00])),
 (<pymanoid.contact.Contact at 0x7f445df61950>,
  array([ 2.03891134e+00,  -1.72398441e+01,   1.65554170e+02,
         -1.58134258e-01,  -1.98530461e+00,   6.34234671e+00]))]
```

The contact gives you the contact frame's position (``contact.p``) and orientation (_e.g._ in the ``contact.R`` rotation matrix). The array is the 6D net wrench applied at the contact and given in the (local) contact frame. See the documentation of the [find supporting wrenches](https://scaron.info/doc/pymanoid/contact-stability.html#pymanoid.contact.ContactSet.find_supporting_wrenches) function for details.

Note that these wrenches are computed as a [contact stability criterion](https://scaron.info/teaching/contact-stability.html), as Pymanoid itself does [not implement dynamics simulation](https://github.com/stephane-caron/pymanoid/wiki/Frequently-Asked-Questions#does-pymanoid-implement-dynamics-simulation).

### Is it possible to read joint torques during my simulation?

Yes, by computing [inverse dynamics](https://scaron.info/doc/pymanoid/forward-kinematics.html#pymanoid.robot.Robot.compute_inverse_dynamics). You will need to provide a vector qdd of joint accelerations, while inverse kinematics will only give you a vector qd of joint velocities at each simulation step (stored in [robot.qd](https://scaron.info/doc/pymanoid/forward-kinematics.html#pymanoid.robot.Robot.qd)). You can take ``qdd`` as the filtered discrete derivative of this vector for instance.
