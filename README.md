# CS411 Spring 2027 · Lab 12: The Image Scaler

Read the included handout. Complete `handle` in `handler.py`. The included `InMemoryStore` models an atomic conditional object write; the public tests check validation, PNG dimensions, and duplicate delivery.

```sh
python -m pip install -r requirements.txt
python -m pytest -q
python benchmark.py
```

The benchmark is a **local proxy** for FaaS timing: it measures module import once as initialization, then one first invocation and five reused-process invocations on the same source image. It isn't a cloud cold-start measurement. Save its CSV output and explain that limitation in the analysis. The unchanged starter imports but fails at the intentional handler TODO.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab12-the-image-scaler.git
cd cs411-2027sp-lab12-the-image-scaler
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

