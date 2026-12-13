# Photo to Three.js module

Builds one Three.js module for each prompt photo through the competition witness. The text visible in the photo is read
first and passed to the module writer. One draft is rewritten round by round, each rewrite kept only when its renders
match the photo better; the late rounds are block edits, and at the twelfth round one closing edit ends the chain when
the budget allows. Rounds planned for a larger model fall back to the main model when the budget does not allow them.
No round runs at maximum effort, and the check after each rewrite is asked on gpt-6.1-terra, so the budget carries one
or two more rounds per photo.
Photos taken at a slant get extra guidance on pose.

Pose of the finished module (renders only, no model calls): an object lower than half its width or depth is leaned 15
degrees, or 22 when it is lower than a fifth, so that its top face, the side such photos show, stays in view; for any
other object, when the photo shows it from above, the module is pitched by 8, 15 or 22 degrees read from outlines
(`miner404/tilt.py`). The fit follows the pose. Calls and credits stay inside the per-prompt limits.

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is in `miner404/versions.py`.

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

Third-party notices: see `NOTICE.md`.
