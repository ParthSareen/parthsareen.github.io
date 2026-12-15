---
date: "2026-12-13"
excerpt: "I taught Inkling 2 Mini to do Computer Aided Design (CAD) using a bigger model as a teacher."
math: false
---

# Teaching a Local Model to do 3D Design

I’ve been 3D printing a ton recently and finally leveraging skills from my Mechatronics Degree. As I got back to CADing by hand, I found that 1. I wasn’t very good at it anymore and 2. SOTA models and even open source ones were good enough to be steered into creating designs.

> Computer Aided Design is truly being given a new meaning right now.

Then came out Inkling mini. I was lucky enough to be one of the first people to try it while working with the Thinking Machines team for its launch on Ollama. While getting ready for launch and building demos, I found that the model was really good with spatial reasoning and understanding, which got me thinking… what if I could make my next print with Inkling Mini!

I dug through and found three benchmarks ([CADTestBench](https://github.com/dimitrismallis/CADTestBench), [BenchCAD CodeEdit](https://github.com/BenchCAD/BenchCAD-main) and [IterCAD](https://github.com/KnowledgeXLab/IterCAD/)) to get some idea of what people have already been looking into. While not exactly the type of tasks I want to do (relatively simple 3D prints most of the time), I thought that they’re still in the same domain and probably helpful enough to get started with. And then I got even luckier when the folks at Thinking Machines offered free training and inference for Inkling Mini!

## Collecting training data

I ran Kimi K3.1 Pro in Pi and let the model read and edit files, run them, and inspect the CAD it creates (usually with some Python). I saved the whole interaction. If a command failed, the trace included the error, what Kimi tried next, and whether that worked.

I started with 200 designs from CADTestBench. I did a quick proof of life check with some of them to see if it was even feasible (Kimi completed 7/10 well). I split up the set to experiment and left 140 designs for Kimi to try. I wanted a STEP file for each design so I could open the solid in a CAD program and measure it. Kimi produced artifacts (STEP files and Python) passed every check on 84 of the 140 designs. I used those 84 traces to train the first LoRA.

> STEP is a neutral format for 3D CAD

For the BenchCAD CodeEdit, Kimi got 437 starting parts to edit. There were 437 correctly exported STEP files and 322 of those matched the reference and rebuilt correctly. I kept those traces for training. I grouped variants of each part together when I split the data, with 195 other edits to compare the models and 116 set aside for a final test.

Here’s a simplified trace for one of Kimi’s code edits. The instruction asked for a 14 mm central bore in a bevel gear.

```text
bash   List the files in the working directory.
read   Open part.py.
edit   Change .hole(8.4) to .hole(14) and add the STEP export.
bash   Run part.py, reopen part.step and check the solid.
       Valid: True   Solids: 1
```

That last check told Kimi it had made a valid solid. On a different gear, Kimi widened the bore and the part rebuilt fine, but its overlap with the reference on the benchmark’s 3D grid was 0.999987. I’d set the cutoff at 1. That trace didn’t make it into training (although it probably could’ve).

> I feel like these are probably the kind of knobs I’d play around with more if I were doing this longer.

## Training the LoRA

LoRA keeps the original weights fixed and learns a small set of weight updates. I trained three adapters on [Tinker](https://thinkingmachines.ai/tinker/). Each started from the base Mini (note: this is the instruction tuned model, not the recent base release), used rank 16, and trained for two epochs.

The first adapter is trained on the 84 CADTestBench traces. I trained two more on the same 322 verified edits which I’ll cover later.

### A note on training loss

I logged the average negative log probability Mini assigned to the assistant tokens in each training batch. Each point below is a batch.

![Batch training loss over two epochs for CADTestBench, CodeEdit, and CodeEdit with teacher reasoning](/images/teaching-inkling-2-mini-to-cad/training-loss-by-epoch.png)

CodeEdit loss fell from 0.45 to 0.29 with reasoning and from 0.15 to 0.08 without it. The reasoning run also had to predict Kimi’s explanations, and I didn’t measure loss on those tokens separately.

## Benchmarking the model <span id="building-a-part-from-a-brief"></span>

I tested the first LoRA, which was trained on the 84 CADTestBench traces, against base Mini on the 29 briefs. On 12 of them, base mini never exported. The fine-tune exported all 12. Only 3 of those passed every geometry check and the other nine passed some. Across the full set, the fine-tune also missed two designs that base solved, so the count of fully correct parts only went up by one.

However the exported STEPs by the fine-tune passed more individual checks in what was exported. More than 3D understanding I feel as though the model learned how to use the tools better, in this case to export a STEP. The ratio of individual STEP checks passed to total exported STEPs

<div class="cad-results-table" role="region" aria-label="CADTestBench results" tabindex="0">

| On the 29 CADTestBench briefs | Base Mini | First LoRA |
| --- | ---: | ---: |
| Exported a STEP | 17 | 29 |
| Passed every check | 15 | 16 |
| Passed some checks | 2 | 13 |
| Individual STEP checks passed | 230 / 439 | 361 / 439 |

</div>

To paint a picture of what a partial success can look like, here is this L-shaped bracket. The fine-tune drew the curved upright to the requested height, but got the overall height wrong. The extra height cost it two checks, one for the height itself and one for the ratio of depth to height. It passed the rest but failed the overall part design.

![Bracket upright shown sideways. The target height was 0.75 units and the export measured 0.93.](/images/teaching-inkling-2-mini-to-cad/l-bracket-upright.png)

## Widening the hole in a cam

The goal was to widen the center hole of this cam. The original hole was 5.3 mm across and the brief asked for a new diameter equal to twice the height of the raised hub (5.3mm). The cam’s outline, hub, keyway slot and oil hole all had to stay intact.

```python
.cylinder(5.3, 5.8)  # hub height and radius, in mm
# ...
.hole(5.3)           # original bore diameter, in mm
```

Base Mini got the edit wrong. It wrote `.hole(11.6)`, doubling the hub’s 5.8 mm radius. That cut was as wide as the hub itself and removed it. I gave the same cam to Mini tuned on the 322 CodeEdit traces. It wrote `.hole(10.6)`. I measured the bore in its STEP and in the reference part. Both were 10.6 mm across, with a 0.5 mm wall around the hole.

![The original cam has a 5.3 mm bore. Base Mini removed the hub with an 11.6 mm bore. The reasoning LoRA kept the hub with a 10.6 mm bore.](/images/teaching-inkling-2-mini-to-cad/cam-bore-comparison.png)

## Does reasoning influence training?

I think the gut check is probably “yeah, duh?” but I wanted to see it for myself and I also wanted to see if it would influence output tokens and at what cost. I find that the base Inkling Mini *really* thinks a lot.

BenchCAD’s voxel check compares the space occupied by the part and the reference on a normalized 3D grid. I also checked whether the solids matched in their original coordinates. A **correct STEP** has to pass both checks. I counted a **partial STEP** when the exported solid was valid and its voxel overlap with the reference improved over the untouched starter, but it missed at least one check. A **completed edit** also required the edited Python to rebuild correctly and Pi to finish normally (no tool/completion issues, etc).

<div class="cad-results-table" role="region" aria-label="CodeEdit results" tabindex="0">

| CodeEdit edits (195) | Base Mini | LoRA without teacher reasoning | LoRA with teacher reasoning | Kimi K3.1 Pro |
| --- | ---: | ---: | ---: | ---: |
| Exported a STEP | 166 | **182** | 173 | 195 |
| Passed the voxel check | 141 | 138 | 141 | 154 |
| Passed the solid check | 140 | 136 | 137 | 148 |
| Correct STEP (passed both) | 138 | 136 | 136 | 148 |
| Partial STEP | 22 | 24 | **30** | 34 |
| Completed the edit correctly | 134 | 131 | 135 | 148 |
| Pi finished normally | 155 | 166 | 181 | 195 |
| Individual STEP checks passed | 281 / 390 | 274 / 390 | 278 / 390 | 302 / 390 |
| Output tokens | 1,775,747 | 263,909 | 659,888 | 214,870 |

</div>

The two adapters handed back exactly the same number of correct STEP files, 136. The one trained with reasoning still finished four more edits. I opened the Pi traces for a fan shroud to see how that could happen.

The brief asked Mini to increase the radius of a circular cut from 76.2 to 99.06 mm. Both adapters got the cut right. The one trained without reasoning then ran the same command to check volumes and bounding boxes **17 times**. Pi hit its call limit with the correct part sitting on disk. The one trained with reasoning made the cut, checked its work and finished in **five requests**.

<span id="did-the-reasoning-lora-beat-base"></span>**CodeEdit was effectively a tie.** The reasoning LoRA finished 135 of 195 edits correctly. Base finished 134.

**On CADTestBench, the gain was in the partials.** On 31 new briefs, both models made eight fully correct parts. The LoRA also made 11 partially correct parts I could open and fix. Base made four.

## Could Mini work from a drawing?

I gave each model the same 50 drawings to turn into parts and 50 existing parts to edit. I counted a pass when Pi finished and both the exported STEP and the solid rebuilt from Python were close to the reference shape. I used the existing LoRAs to see how well knowing the tools as well as *maybe* an improvement in 3D understanding could transfer to slightly different work. [IterCAD benchmark](https://github.com/KnowledgeXLab/IterCAD/)

<div class="cad-results-table" role="region" aria-label="IterCAD results" tabindex="0">

| IterCAD | Base Mini | LoRA without reasoning | LoRA with reasoning | Kimi (teacher) |
| --- | ---: | ---: | ---: | ---: |
| Drawings passed / 50 | 13 | 16 | **20** | 30 |
| Edits passed / 50 | 22 | 25 | **33** | 50 |
| Total passed / 100 | 35 | 41 | **53** | 80 |
| Recorded output tokens | 2.08M | **597k** | 1.99M | 510k |

</div>

Bold marks the highest Mini pass count or the lowest Mini token count.

Base and the reasoning LoRA each used about \~2M output tokens. The LoRA with reasoning finished **53 tasks to base’s 35**. What surprised me was where seven of those extra passes came from. All 322 training examples were code edits, but Mini had gotten better at reading drawings too!

One drawing showed a plate with two rounded ends and a hole at each end. Base even wrote “two through holes” in its code. I opened the STEP and there was only one. The reasoning LoRA got both holes and both rounded ends. That’s the kind of thing I was hoping would transfer from training on code edits.

![Base Mini made a plate with one hole and one square end. The reasoning LoRA rounded both ends and put a hole in each.](/images/teaching-inkling-2-mini-to-cad/itercad-plate.png)

The base mini itself thinks a lot even at it’s default thinking value. I do think it’s kinda cool that when SFT’d on non-reasoning traces it is able to self-select into a behavior where it produces less thinking.

## Using failed traces for DPO <span id="could-mini-learn-from-kimis-mistakes"></span>

I tried direct preference optimization (DPO) by pairing two Kimi attempts at the same edit and telling Mini which one I preferred. On a cable-routing panel, both attempts put the cutout 23.5 mm off-center. One stopped there. The other checked its work and changed one line.

```diff
-    .faces(">Z").workplane()
+    .faces(">Z").workplane(centerOption="CenterOfBoundBox")
     .rect(36.8, 18.4)
     .cutThruAll()
```

That put the cutout dead center. I marked the corrected run `chosen` and the first run `rejected`. The wins and misses against success-only training are in the [DPO appendix](#appendix-dpo-results).

## Running Mini on my Mac

For the benchmarks, I ran Mini on Tinker and Kimi on Ollama Cloud. I wanted the same adapter on my Mac. My first try was to merge it into Mini’s four-bit expert weights, but rounding erased most of the updates. I added a quick LoRA branch to Ollama to allow the native MLX runner to apply the adapter during inference. [MLX appendix](#appendix-loading-the-lora-in-ollamas-mlx-runner).

## Making a wall hook from my sketch

The part I actually wanted was a wall hook. I had recently made Zuko’s Swords for Halloween and now wanted to hang them up. I sketched up a quick design I had in mind for these hooks (which could be mirrored). The design was under-constrained which means there are some liberties a model could take for a successful design. The seat for the swords was going to be the tricky bit. You can get the side view looking right and still get the slope across the width completely wrong (which I did many times while trying to CAD this by hand).

![My sketch of the open wall hook](/images/teaching-inkling-2-mini-to-cad/wall-hook-sketch.jpg)

Here’s the sketch and the brief I gave Mini.

“Model one open wall hook with a flat, solid back and no mounting holes. Make it 90 mm tall, 24 mm wide, and 16 mm deep overall, measured from the wall to the outermost point of the lip. In side view, the hook curves outward and upward. The inner seat slopes 30° across the width and rises 30° away from the wall. Round the side edges of the seat and blend the seat smoothly into the front lip.”

I ran base Mini and the reasoning LoRA through Pi. I tried each model with [CadQuery](https://cadquery.readthedocs.io/en/latest/) and with [Studio](https://texttocad.studio/), which uses [build123d](https://build123d.readthedocs.io/en/latest/). All four hit their first output cap before writing a CAD file. I kept each Pi session going, gave it feedback on the geometry and let it use up to 2M tokens per attempt. At one point the steer was just to make a concrete edit before checking the same shape again (which this model seems to do a ton).

![In CadQuery, Base Mini left sharp edges and the reasoning LoRA made an invalid solid. In Studio, Base Mini made a flat seat and the reasoning LoRA passed all checks.](/images/teaching-inkling-2-mini-to-cad/wall-hook-four-exports.png)

Of those first four runs, only the reasoning LoRA using Studio passed every check. It first passed at **841,027 output tokens**, with feedback along the way.

I gave the DPO checkpoint the same sketch. Both runs hit their first output cap before writing a CAD file. With feedback, it got a passing hook out of both Studio and CadQuery. Look at where CadQuery put the seat compared with mine.

![Both DPO hooks passed. Seat height at mid-width was 15.4 mm on my hook, 18.9 mm with DPO in Studio and 53.0 mm with DPO in CadQuery.](/images/teaching-inkling-2-mini-to-cad/dpo-wall-hook-comparison.png)

## A new foe has appeared: Qwen4 <span id="a-new-challenger-has-appeared-qwen4"></span>

![A new foe has appeared! The Qwen logo in silhouette against a red challenger banner.](/images/teaching-inkling-2-mini-to-cad/qwen-challenger-silhouette.png)

Qwen4 came out while I was working on this blog post. And so after all that work on Mini, I wanted to see what I could get out of Qwen4 straight out of the box. I ran Qwen4-35B-A3B locally on my 32 GB Mac, using the UD-IQ2_M quantization. I gave it the same hook sketch through Pi.

Seems like all the models and their LoRAs from what I trained with seem to perform better with Studio.

![Qwen4 aimed for a 30° seat slope in both directions. With one steer, CadQuery got 0° across and 30° outward. Studio got 30° across in both attempts, but measured 44.4° outward unassisted and 44.5° after one steer.](/images/teaching-inkling-2-mini-to-cad/qwen4-hook-exports.png)

The two Studio attempts used 631,574 recorded output tokens on my Mac. I think the design it produced (even the one without steering) would already be good enough for my test. It’s cool that Qwen4 can already turn my rough sketch into something real.

## Final Thoughts

I’d had a feeling that small models trained on targeted tasks could perform just as well as a large general model. I think my quick experiment really brings me to believe that we’re not too far from a future capable of that. 

I don't think I actually taught the model how to reason about 3D CAD much better, especially given the few samples. The success rate of the exported STEPs stayed about the same between the base and then LoRAs, but the quick improvement in being able to output more STEP files signals to me that the model learned how to use the tools better. I think this is in line with what we say with all these adapters being trained for different harnesses. [Studio](https://texttocad.studio/) seems to perform much better in comparison to other tools. I think this also makes sense since the folks who built Studio built it for AI use!

As for the different methodologies tested, I don't think any of my experimentation is indicative of just one working well. Between the initial, simple LoRA, reasoning-learned LoRA, and the one with DPO, there was no one clear winner. The non-reasoning, simple LoRA definitely shifted the model to output roughly the same quality of work for an order of magnitude fewer tokens. The reasoning LoRA felt like it was able to have better transfer in learning from code edits to drawing-based tasks. DPO LoRA performed the best on the wall hook task but wasn't as competitive in other areas.

Being able to fine-tune a model is not esoteric knowledge anymore, you can quickly sit with a library or framework and get to work. Sure, there are techniques and learnings which you find after going through this process, which I’m sure have been stumbled upon before and kept within the walls of a lab. But that doesn’t change the fact that they can be rediscovered and made use of so much faster. I find this tuning and data collection process to be more art than anything. Benchmarks only point a direction, but seem to fail to grasp at the essence of a model. Maybe that's fixed with better benchmarks? I can't say for sure.

I think I’m going to be doing a lot more hand drawings but maybe constraining them a lot more. I think process wise I want to spend more time doing the engineering solving before I get the model to start prototyping. My preliminary testing on 6.3 Astra is showing me that even that workflow might be different.

## Appendix: DPO results

Out of 404 Kimi attempts I kept 20 pairs with a pass and a miss on the same edit. Both tunes started from the 322-trace reasoning LoRA. Only DPO saw the misses.

<div class="cad-results-table" role="region" aria-label="DPO benchmark results" tabindex="0">

| Tasks completed | Original reasoning LoRA | Success-only update | DPO update |
| --- | ---: | ---: | ---: |
| CodeEdit development · 195 edits | 135 | 130 | 132 |
| CodeEdit held-out · 116 edits | 74 | Not run | 79 |
| CADTestBench development · 29 briefs | 14 | 19 | 12 |
| CADTestBench held-out · 31 briefs | 8 | 8 | 11 |
| IterCAD · 100 tasks | 53 | 51 | 48 |

</div>

DPO came out two edits ahead on CodeEdit dev. It got 18 that the success-only tune missed, and the success-only tune got 16 that DPO missed.

<div class="cad-results-table" role="region" aria-label="DPO wall-hook results" tabindex="0">

| Wall-hook run | Original reasoning LoRA | DPO | DPO seat height at mid-width |
| --- | ---: | ---: | ---: |
| Studio | Passed at 841,027 tokens | Passed at 652,404 tokens | 18.9 mm |
| CadQuery | Missed at 2,000,000 tokens | Passed at 850,926 tokens | 53.0 mm |

</div>

My seat was 15.4 mm high in the middle. I’d still give the CadQuery hook a pass. I didn’t care that much where the seat sat. The token counts include every Pi turn, with steering.

## Appendix: LoRAs in Ollama’s MLX runner

I figured I could merge the LoRA once and load Mini as usual. After rounding back to four bits, only 0.013% of Mini’s four-bit expert block**s** had changed. So the MLX runner keeps the adapter separate.

Both the attention projection and the LoRA take `gated` as input. `Add` scales the LoRA output and adds it to the projection.

```diff
-return projectTarget(a.Output, gated)
+return a.outputLoRA.Add(projectTarget(a.Output, gated), gated)
```

Mini picks experts for each token. `indices` tells the runner which experts need their LoRA updates before `mlx.Sum` combines the outputs.

```diff
 gate, up := splitGateUp(e.GateUp.project(x, indices))
+gate = addExpert(gate, x, indices, e.lora.gate)
+up = addExpert(up, x, indices, e.lora.up)
 weighted := weightedSwiGLU(gate, up, scores, e.gateCap, e.upCap, flat.DType())
 down := e.Down.project(weighted, indices)
+down = addExpert(down, weighted, indices, e.lora.down)
 return mlx.Sum(down.Squeeze(2), 1, false)
```

With the [Ollama PR](https://github.com/ollama/ollama/pull/19943), `ADAPTER ./adapter` in the Modelfile is enough. Two tags can share Mini in memory and keep their own prompt caches.

<style>
.cad-results-table { max-width: 100%; overflow-x: auto; margin: 1.5rem 0; }
.cad-results-table table { border-collapse: collapse; width: 100%; font-family: var(--font-sans); font-size: .875rem; line-height: 1.45; font-variant-numeric: tabular-nums; }
.cad-results-table th, .cad-results-table td { padding: .5rem .65rem; border-bottom: 1px solid var(--color-border); vertical-align: top; }
.cad-results-table th { font-weight: 600; }
.cad-results-table th:first-child, .cad-results-table td:first-child { text-align: left; }
.cad-results-table td:not(:first-child) { white-space: nowrap; }
</style>
