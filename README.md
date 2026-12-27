<a href="https://virajbhardwaj.vercel.app/"><img src="images/banner.gif" width="100%" alt="Viraj Bhardwaj. I build robots and train models. A robot dog walks from room to room while its LiDAR maps what it can see, point by point."></a>

I'm a first-year B.Tech Computer Science student at Thapar Institute (TIET). I build robots and embedded systems, and I train machine-learning models on my laptop.

The scan above is a simulation. You can press **Start lidar** yourself on [my website](https://virajbhardwaj.vercel.app/), where every project has its own page.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://virajbhardwaj.vercel.app/projects/robodog"><img src="images/robodog.gif" width="100%" alt="The real RoboDog on a workbench, moving its legs."></a>
      <h3>RoboDog</h3>
      <p>A team-built, 12-servo robot dog on ROS 2. In simulation it maps a room and walks to a goal by itself. The real one stands, takes short walks and tracks its position with a LiDAR.</p>
      <p><a href="https://virajbhardwaj.vercel.app/projects/robodog">Project page and 3D model</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/VirajBhardwaj/autoresearch-custom"><img src="images/autoresearch.png" width="100%" alt="Chart of 47 training experiments. The best score falls from 1.278 to 1.158 bits per byte."></a>
      <h3>Autoresearch on a laptop GPU</h3>
      <p>An AI agent edits the training code, runs a 5-minute experiment and keeps what works, all in 8 GB of GPU memory. A repeat of the best setup scored 1.175. Adapted from Karpathy's autoresearch.</p>
      <p><a href="https://github.com/VirajBhardwaj/autoresearch-custom">Code</a> · <a href="https://virajbhardwaj.vercel.app/projects/autoresearch">Project page</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://virajbhardwaj.vercel.app/projects/gaze-cursor#try"><img src="images/gaze-cursor.gif" width="100%" alt="Webcam view with dots on the eyes. A small box shows where on the screen they are looking."></a>
      <h3>Gaze cursor</h3>
      <p>Moves the mouse cursor to where you look, with nothing but a laptop webcam. In one test it was 116 pixels off on average on a 1920 × 1200 screen: fine for large targets, not for small buttons.</p>
      <p><a href="https://virajbhardwaj.vercel.app/projects/gaze-cursor#try">Try it in your browser</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=QPtTALVy8Zs"><img src="images/glove.jpg" width="100%" alt="A cotton glove with a flex sensor along each finger, wired to a box strapped to the forearm."></a>
      <h3>Sign-language glove</h3>
      <p>Flex sensors and an Arduino recognise a set of American Sign Language signs. The glove sends each one over Bluetooth to an app, which says it out loud.</p>
      <p><a href="https://www.youtube.com/watch?v=QPtTALVy8Zs">Video</a> · <a href="https://virajbhardwaj.vercel.app/projects/glove">Project page and 3D model</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/VirajBhardwaj/gpt2-from-scratch"><img src="images/gpt2.png" width="100%" alt="Chart of the training loss falling from 11.00 to 6.03 over 50 steps."></a>
      <h3>GPT-2 from scratch</h3>
      <p>The 124M GPT-2 architecture and its training loop in PyTorch, plus a separate BPE tokenizer. The chart is a short test run, not a fully trained model. Follows Karpathy's lecture and nanoGPT.</p>
      <p><a href="https://github.com/VirajBhardwaj/gpt2-from-scratch">Code</a> · <a href="https://virajbhardwaj.vercel.app/projects/gpt2">Project page</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=Idf1KlVvuXk"><img src="images/gesture-car.jpg" width="100%" alt="A small four-wheeled car with yellow wheels and loose wiring, next to the black band that is worn on the hand."></a>
      <h3>Gesture-controlled car</h3>
      <p>Tilt your hand and the car drives. A motion sensor in a hand band feels the tilt, and a radio sends it to the car. No joystick and no phone.</p>
      <p><a href="https://www.youtube.com/watch?v=Idf1KlVvuXk">Video</a> · <a href="https://virajbhardwaj.vercel.app/projects/gesture-car">Project page and 3D model</a></p>
    </td>
  </tr>
</table>

Also here: [robotdog](https://github.com/VirajBhardwaj/robotdog), ESP32 code for an 8-servo robot dog that walks, crouches and levels itself with an MPU6050.

## Working on now

- **RoboDog:** bringing the mapping and the trained walk from simulation to the real robot.
- **Cubli:** recreating ETH Zurich's cube that balances on one corner using spinning wheels inside it. The plan is to train it in simulation, then 3D print it. It doesn't balance yet.

## Tools I use

**Robots** ROS 2 · MuJoCo · Jetson · ESP32 · Arduino · LiDAR and IMUs<br>
**Machine learning** PyTorch · OpenCV · MediaPipe<br>
**Languages** Python · C++

## Won along the way

INSPIRE Awards MANAK with a gesture-control glove, and state-level robotics competitions since 6th standard.
