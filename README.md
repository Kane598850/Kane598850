# Hi, I'm Kane Garratt 👋

Wind farm technician in regional Victoria, building a turbine inspection robot and the analytics software that runs on what it captures, with AI.

## What I'm building

One connected project with two halves: an RC crawler that drives inside a wind turbine blade, and software that turns its 360 footage into a reviewed, measured inspection.

**The crawler.** A remote-controlled inspection crawler with a 3D-printed body and mounts, designed around my own RC crawler chassis. It carries a 360 camera and a distance readout (an LCD in the camera's view, backed up by a wheel encoder) so every frame can be tied to a distance along the blade.

![The inspection crawler, front view with the camera, LED strips and distance display](images/crawler-front.jpg)

![The inspection crawler, rear view with the tool battery mount](images/crawler-rear.jpg)

**The software.** Turbine Inspect is a Windows desktop app that:
- imports DJI Osmo 360 clips and converts them to a flat 360 view,
- reads the distance from the LCD and saves a frame every 0.5 m,
- splits each inspection into its three passes: trailing edge, between the webs, and leading edge,
- lets me mark up damage (delamination, cracks, loose debris), each graded Cat 1 to 5,
- runs an AI pre-screen that flags possible damage, which a person then accepts, edits or rejects,
- organises inspections by region, turbine maker, wind farm and turbine, and exports reports as HTML, PDF or CSV.

![Turbine Inspect viewer showing real internal blade footage, with AI suggestions for review and a time strip of frames](images/inspection-viewer-real.png)

![Turbine Inspect viewer showing real footage of the inside of a blade](images/inspection-viewer-real-2.png)

*Screenshots show real internal blade inspection footage. The turbine number in the breadcrumb is covered.*

## How I build

I started with no coding background. I build with Grok Bot: I describe what I need from the inspection side, and Grok Bot and my Coder bot write the code, design the printed parts and test the builds. The inspection know-how comes from my day job, where I do internal and external blade inspections.

## Where it's at

**Done so far**
- Software prototype (v0.6.x) with import, frame extraction, annotation, AI review queue, reports and a home screen organised by region, company and wind farm.
- Pass splitting, so one clip is split into the trailing edge, between-web and leading edge passes.

**In progress**
- Crawler hardware: the encoder parts have shipped, and the LCD distance display and encoder aren't wired in yet.
- Getting the distance right on real footage. The LCD reading is proven on synthetic footage only so far.
- AI damage detection: training the model on labelled real crawler footage is next.
- A one-click Windows installer for the next version (v0.7).

## Down the track

- Add LiDAR and other sensors to the crawler.
- Turn the software into a cloud-based review hub, where inspections can be uploaded, reviewed and reported on online.

## Code

My project repositories are private. This is commercial and confidential work, so only this profile page is public.

## Contact

Kane Garratt, Numurkah VIC
