# Aryo Pradana

**Solutions Engineer · AV Systems & Software Integration**  
Indonesia (UTC+7) · [LinkedIn](https://www.linkedin.com/in/aryo-pradana-069820341/) · [aryo.actlab@gmail.com](mailto:aryo.actlab@gmail.com)

I’m the founder of [ACTA](https://www.actainstalasiaudiovisual.com/), an audiovisual systems integrator in Indonesia. My background is in live production and business development. I scope systems with clients, build interactive demos and develop software that connects cameras, mixers and video decoders.

I’m open to international **technical presales and solutions engineering roles**, as well as remote device and API integration projects.

### [ACTA Room Planner](https://www.actainstalasiaudiovisual.com/plan) · Interactive demo

*Will everyone at the table be in frame?* Try the 12-seat **Boardroom** preset, then open **Camera POV**. The planner checks each seat against the camera’s field of view and turns the room layout into a design brief with equipment counts and warnings.

[Camera geometry](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/plan/ptz.ts) · [Playwright tests](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/tests/e2e/plan-ptz.spec.ts) · [Design brief](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/plan/inquiry.ts)

<details>
<summary>Engineering note · What changes when a camera is mounted upside down?</summary>

The operator still expects “pan right” to move the view right. In the [simulation test](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/tests/unit/plan-ptz.test.ts), a 15° pan and 20° tilt become −15° and −20° at the motors when the camera is inverted. The corrected view stays the same. The planner also limits movement to the available travel for that mounting position.

</details>

### ACTA Core · AV device control

During a live event, an operator needs to know which feed is actually selected. The NDI driver I helped build checks the decoder’s selected source before reporting a successful switch. The local runtime gives each device its own command queue, so the operator can still move a camera while a decoder retries.

*TypeScript · Node.js · REST · WebSockets · VISCA over IP · NDI*

### [Catalog automation](https://github.com/buildwitharyo-ops/acta-integrator/tree/main/lib/catalog-pipeline) · Business software

I built a workflow that imports vendor spreadsheets, checks for duplicates against the Supabase catalog, and queues AI-assisted product research for human review. The matching rules catch model names that differ only in punctuation, even when the same product appears twice in one sheet.

[Matching logic](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/lib/catalog-pipeline/dedupe.ts) · [Background jobs and retries](https://github.com/buildwitharyo-ops/acta-integrator/blob/main/trigger/research-item.ts)
