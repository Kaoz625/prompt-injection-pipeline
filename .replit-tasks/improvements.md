> **REPLIT AGENT — START BUILDING IMMEDIATELY**
> Read this entire file, then start on Task 1 right now. Do not ask questions. Do not wait for input. Build everything in the task list, commit each completed task with prefix `replit: `, and push to main. When all tasks are done, run the project and verify it works.


# Prompt Injection Pipeline — Replit Agent Build Spec

Build from scratch. Commit with "replit: " prefix.

## Purpose
Auto-generates hundreds of image/video/audio prompts from seed topics using Claude. Feeds all other pipelines. Runs infinitely or in batch mode.

## Stack
- Python 3.11+, anthropic>=0.39.0, python-dotenv, tqdm, schedule

## Tasks

### 1. topic_loader.py
Load topics from `topics/seeds.txt` (one per line). Cycle infinitely. Support adding topics via CLI.

### 2. prompt_generator.py
```python
def generate_prompts(topic: str, count=10, style="image|video|audio|story", adult=False) -> list[str]:
    """Calls claude-sonnet-4-6 to generate `count` diverse prompts for the topic."""
```
System: "You are a creative director. Generate {count} unique, vivid {style} generation prompts about: {topic}. Each prompt on its own line. Be specific, varied, and cinematic. Never include minors."
Adult flag: allow mature themes when True.
Cache to `prompt_cache/{topic}_{style}.json`.

### 3. output_router.py
Route generated prompts to other pipelines by writing to their input queues:
- `../infinite-image-pipeline/queue/pending.jsonl`
- `../infinite-video-pipeline/queue/pending.jsonl`  
- `../infinite-audio-pipeline/queue/pending.jsonl`
- `../infinite-story-pipeline/queue/pending.jsonl`
Each line: `{"prompt": "...", "style": "...", "adult": false, "source_topic": "..."}`

### 4. main.py CLI
```
python main.py generate --topic "NYC nightlife" --count 20 --style image
python main.py batch --topics topics/seeds.txt --count 10 --route all
python main.py infinite --delay 30  # generate + route every 30s
```

### 5. topics/seeds.txt
50 seed topics: landscapes, fashion, urban life, abstract, architecture, portraits, food, tech, nature, nyc-specific.

### 6. requirements.txt + .env.example
```
ANTHROPIC_API_KEY=
```