<img src="https://github.com/RC-6989/RC-6989/raw/23a4a95c5d35c85b7f35e16f5196192027f753a4/signal.svg" width="100%" alt="Rohit Chavali · Waterloo Computer Engineering · Associate Software Engineer at Fingerprint" />

<p align="center"><a href="https://www.rohitchavali.com"><b>Portfolio ↗</b></a>　 /　 <a href="https://www.rohitchavali.com/Rohit_Chavali_Resume.pdf">Résumé</a>　 /　 <a href="https://www.linkedin.com/in/rohitchavali/">LinkedIn</a>　 /　 <a href="https://www.rohitchavali.com/projects">Demos ↗</a></p>

At **Fingerprint**, I track detection failures across **500+ AI agents** and turn misclassified browser requests into regression tests. Before that, I built computer vision pipelines at **Phydata** that turned human demonstrations into robot training data.

### Tech stack

<table width="100%"><tr>
<td align="center" width="33%"><b>Languages</b><br><br><img src="https://skillicons.dev/icons?i=cpp,py,ts,js&amp;theme=dark" height="32" alt="C++ · Python · TypeScript · JavaScript"/><br><br><sub>C++ · Python<br>TypeScript · JavaScript</sub></td>
<td align="center" width="33%"><b>Vision & data</b><br><br><img src="https://skillicons.dev/icons?i=opencv,sqlite&amp;theme=dark" height="32" alt="OpenCV · NumPy · MediaPipe · SQLite"/><br><br><sub>OpenCV · SQLite<br>NumPy · MediaPipe</sub></td>
<td align="center" width="33%"><b>Web</b><br><br><img src="https://skillicons.dev/icons?i=nextjs,nodejs,flask&amp;theme=dark" height="32" alt="Next.js · Node.js · Flask · Canvas"/><br><br><sub>Next.js · Node.js<br>Flask · Canvas</sub></td>
</tr></table>

### Project spotlight　 /　 [VoxelScope ↗](https://www.rohitchavali.com/voxelscope)

How much did the area around Autzen Stadium change in 13 years? I compared two LiDAR surveys from 2010 and 2023, then checked my C++ implementation against NumPy. Both produced the same elevation grid.

```text
13.1M points   /   elevation grid

C++     ███                                72 ms
NumPy   ████████████████████████████████  861 ms
```

[Explore the map ↗](https://www.rohitchavali.com/voxelscope) · Draw a box around the stadium to measure the change.

### More to try

| Project | What you can do | |
| :--- | :--- | :--- |
| **[Media Workbench](https://github.com/RC-6989/media-workbench)** | Recover a pen’s path from video and export it as editable strokes. | [Trace ↗](https://media-workbench-rust.vercel.app/#pen) |
| **[Tool School](https://github.com/RC-6989/tool-school)** | See why a valid API call can refund $250 instead of $25. | [Test ↗](https://www.rohitchavali.com/tool-school) |
| **[AeroPy](https://github.com/RC-6989/AeroPy)** | Control a computer with hand gestures. **1st place at HackTheWoods.** | [Story ↗](https://devpost.com/software/aeropy) |
| **[Sentinel](https://github.com/RC-6989/Sentinel)** | Decide which actions an agent can take without human approval. | [Simulate ↗](https://trysentinelapp.vercel.app/) |

<details>
<summary><b>How the pen tracker works</b></summary>

A camera rarely looks straight down at the paper. In [Media Workbench](https://media-workbench-rust.vercel.app/#pen), mark the page corners to correct the perspective. Track the nib, grip or shaft, then review possible pen lifts so separate strokes stay separate. Export the path or the timestamped coordinates.

</details>
