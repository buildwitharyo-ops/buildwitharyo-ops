# Aryo Pradana

**Solutions Engineer · AV systems & software integration**  
Indonesia (UTC+7) · [LinkedIn](https://www.linkedin.com/in/aryo-pradana-069820341/) · [Email](mailto:aryo.actlab@gmail.com)

I founded [ACTA](https://www.actainstalasiaudiovisual.com/) to design and install audiovisual systems. I build software that lets clients try a room before installation and gives operators control of the equipment once it’s in use.

<p align="center">
<a href="https://acta-virtual-experience.aryopradana31.chatgpt.site/#cinematic"><img src="assets/showroom.jpg" width="100%" alt="ACTA Virtual Experience — play the 60-second 3D showroom tour from the Grand Lobby"></a>
<br>
<a href="https://acta-virtual-experience.aryopradana31.chatgpt.site/#boardroom"><img src="assets/boardroom.jpg" width="49%" alt="Open the Executive Boardroom and try speaker tracking"></a> <a href="https://acta-virtual-experience.aryopradana31.chatgpt.site/#kelas"><img src="assets/classroom.jpg" width="49%" alt="Open the Hybrid Classroom and try the remote student view"></a>
</p>

**[Launch live demo ↗](https://acta-virtual-experience.aryopradana31.chatgpt.site/#cinematic)** &nbsp; · &nbsp; [Explore freely](https://acta-virtual-experience.aryopradana31.chatgpt.site/#lobby) &nbsp; · &nbsp; [Room gallery](https://acta-virtual-experience.aryopradana31.chatgpt.site/gallery.html)

### ACTA Virtual Experience

*What will someone joining remotely see when a different person starts speaking?* I built this interactive 3D showroom to answer that question during sales calls. It runs in the browser using **WebGL 2** and scenes modeled in **Blender**.

- **[Boardroom](https://acta-virtual-experience.aryopradana31.chatgpt.site/#boardroom)** — Select **Auto Tracking** to watch a simulated PTZ camera follow four speakers. Open **X-Ray** to trace the video signal.
- **[Hybrid Classroom](https://acta-virtual-experience.aryopradana31.chatgpt.site/#kelas)** — Select **Remote view** to switch between the camera feed and the lesson slides from a student’s perspective.

<details>
<summary>How the simulation works</summary>

The classroom uses virtual microphone activity and each speaker’s position to steer two cameras. The teacher and remote student share the same slide and whiteboard state. The demo runs locally in the browser without accessing a visitor’s camera or microphone.

The 60-second tour moves through 11 camera shots in the same 3D scene. Select **Explore** during the tour to take control of the room. Browsers without WebGL 2 open a still gallery.

</details>

## More work

**ACTA Core · Device control**  
I helped build a Node.js runtime that checks which source an NDI decoder actually selected before reporting a successful switch. Each device has its own command queue so an operator can move a camera while a decoder retries.

**ACTA OS · Sales and project delivery**  
I connected the CRM and project tracker so both teams work from the same meeting notes. An edit check prevents one person from silently overwriting another’s changes.

**[ACTA Room Planner](https://www.actainstalasiaudiovisual.com/plan) · Camera coverage**  
Pick the 12-seat Boardroom preset and open **Camera POV** to check every seat against the camera’s field of view. The planner turns the layout into an equipment list and design brief.  
[Camera geometry](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/plan/ptz.ts) · [Simulation tests](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/tests/unit/plan-ptz.test.ts) · [Design brief](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/plan/inquiry.ts)

**[Catalog automation](https://github.com/buildwitharyo-ops/acta-integrator/tree/main/lib/catalog-pipeline) · Data integration**  
I built a vendor spreadsheet importer that detects duplicate models, checks them against a Supabase catalog and queues product research for human review.  
[Matching logic](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/catalog-pipeline/dedupe.ts) · [Background jobs](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/trigger/research-item.ts)

---

Open to international **solutions engineering and technical presales roles**, plus remote device and API integration projects. [Get in touch](mailto:aryo.actlab@gmail.com)
