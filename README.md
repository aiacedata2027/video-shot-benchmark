# Compare first-frame video models by cost per usable shot

<!-- adc-guide-date=2026-12-20 -->

A polished clip can still miss the action it was supposed to show. This guide adapts an Ace Data Cloud experiment with Seedance 2.5, HappyWan, and HappyWan Prime into a workflow for testing a five-second shot. Keep the brief and starting image fixed, judge each clip against the same criteria, and calculate what it costs to get a clip you can actually use.

## 1. Make a brief you can score

You need one 16:9 starting image you have permission to use, a player with frame stepping, and Python 3 for the offline exercise. Only the optional live step needs a key and a fetchable HTTPS image URL.

Try a tabletop product reveal. Place a closed, unbranded box left of center and leave room on the right for its lid. Save the exact source image and UTF-8 prompt once, then reuse them. Request five seconds, 720p, 16:9, and no generated audio where supported; log any parameter you cannot match rather than calling the test equivalent.

> 0–1 s: Hold the opening composition on the closed box. 1–3 s: One hand slides the lid to the right, revealing a watch. 3–5 s: Hold on the fully revealed watch. Use one continuous shot. Keep the box, watch, and table stable; no cuts or changes of viewpoint.

Record model, task ID, actual duration and dimensions, charge, and pass/fail reason. If practical, hide the model names during review. Mark a clip usable only if the lid moves relative to the box, the watch is visible at the end, and the shot is continuous with stable props. A camera move that merely makes the lid look displaced is a fail. If the action is ambiguous at normal speed, step through the reveal before scoring.

## 2. Run the cost calculation offline

Save as `review_cost.py` and run `python3 review_cost.py`. The Credit amounts are reported charges from the source experiment; the accept/reject flags are **invented fixtures**, not assessments of those clips.

```python
from decimal import Decimal

attempts = [
    ('happywan', '5.2562', False),
    ('happywan-prime', '9.1983', True),
    ('Seedance 2.5', '12.7826', True),
]

for model in dict.fromkeys(row[0] for row in attempts):
    group = [row for row in attempts if row[0] == model]
    spent = sum(Decimal(cost) for _, cost, _ in group)
    accepted = sum(usable for _, _, usable in group)
    per_usable = f'{spent / accepted:.4f} Credits' if accepted else 'n/a'
    print(f'{model}: {accepted}/{len(group)} usable; {per_usable} per usable clip')
```

```text
happywan: 0/1 usable; n/a per usable clip
happywan-prime: 1/1 usable; 9.1983 Credits per usable clip
Seedance 2.5: 1/1 usable; 12.7826 Credits per usable clip
```

Include charged rejected attempts in the numerator. If no clip passes, report the spend and zero usable clips, not a cost of zero. Track shared setup costs separately: Ace Data Cloud reported 27.2371 Credits for the three clips plus 0.2200 Credits for the first frame. These are historical charges, not current quotes or USD prices. Each model had only one sample, one submitted prompt had an encoding issue, and the source did not complete a reliable frame-by-frame review. The original article provides all three clips if you want to practice reviewing existing footage without generating any video.

## 3. Optionally submit one HappyWan first-frame job

Set `FIRST_FRAME_URL` to your own fetchable image URL and `ACEDATA_API_KEY` to your key. The example uses `curl` and `jq`. **This step can incur charges**; it was not run for this guide. To run the Prime variant, set `VIDEO_MODEL=happywan-prime` and keep the other inputs fixed.

```sh
: "${ACEDATA_API_KEY:?Set ACEDATA_API_KEY first}"
: "${FIRST_FRAME_URL:?Set FIRST_FRAME_URL first}"

jq -n --arg model "${VIDEO_MODEL:-happywan}" --arg frame "$FIRST_FRAME_URL" '{
  model: $model,
  prompt: "0-1 s: hold on the closed box. 1-3 s: one hand slides the lid right to reveal a watch. 3-5 s: hold on the watch. One continuous shot; stable props and camera.",
  media: [{type: "first_frame", url: $frame}],
  duration: 5, resolution: "720P", ratio: "16:9", audio: false, async: true
}' | curl --silent --show-error --fail-with-body --max-time 45 \
  -H "Authorization: Bearer $ACEDATA_API_KEY" \
  -H 'Content-Type: application/json' --data-binary @- \
  https://api.acedata.cloud/wan/videos
```

Save the returned `task_id` as `TASK_ID`. Retrieve that same job rather than resubmitting generation:

```sh
: "${TASK_ID:?Set TASK_ID from the submission response}"

jq -n --arg id "$TASK_ID" '{action: "retrieve", id: $id}' |
  curl --silent --show-error --fail-with-body --max-time 45 \
    -H "Authorization: Bearer $ACEDATA_API_KEY" \
    -H 'Content-Type: application/json' --data-binary @- \
    https://api.acedata.cloud/wan/tasks
```

Expect a task ID at submission and `data.video_url` on successful retrieval. Save the returned usage and cost alongside the score. If the job is pending, wait and retrieve it again with the same ID. To add Seedance, map the brief onto its own integration rather than sending the Wan payload unchanged; the original comparison records `doubao-seedance-2-5-260628` as the Seedance model ID.

## Common failures

| Symptom | What to check |
| --- | --- |
| The first frame is rejected | Check URL accessibility and expiry. Use `first_frame` in `media`; don't mix first/last-frame and reference-material modes. |
| The prompt changes between jobs | Store the prompt as UTF-8 and compare the decoded text in each prepared JSON body before submission. |
| Submission times out | Look for an existing task in your usage records before retrying. A client timeout doesn't prove the service rejected the job. |
| The clips pass technically but fail the brief | Reduce the shot to one essential action and one stable camera setup, then use the revised brief for all models in a separate comparison. |

## Sources

- [Ace Data Cloud: One first frame, three video models](https://platform.acedata.cloud/blog/seedance-25-happywan-sword-immortal-video-comparison?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=video_shot_benchmark_readme_source_blog)
- [Ace Data Cloud: Wan / HappyWan video API integration guide](https://platform.acedata.cloud/documents/wan-videos-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=video_shot_benchmark_readme_docs)
