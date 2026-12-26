# SSD-VLA · Comb10 simulator bundle

A Git mirror of the [Comb10 v1 release](https://github.com/Liu-Qi-SEU/ssd-vla/releases/tag/comb10-sim-v1) for machines that can reach GitHub Git but cannot download release attachments. Linux x86-64, CPython 3.10. No Git LFS required. The model and training data are separate.

From an updated [SSD-VLA](https://github.com/Liu-Qi-SEU/ssd-vla) checkout, run `bash sim.sh --git` in a second terminal after the policy says READY. To download without starting the simulator, use `bash sim.sh --git --download-only`. Retry the same command after a network interruption. The launcher verifies the reconstructed archive before extracting it.

For manual transfer, run these commands from the SSD-VLA project root instead:

~~~bash
git clone --depth 1 https://github.com/Liu-Qi-SEU/ssd-vla-sim.git third_party/sim-pack
cat third_party/sim-pack/part-0[1-6] > comb10-linux-py310-v1.tar.gz
sha256sum -c third_party/sim-pack/SHA256SUMS
bash sim.sh --offline
~~~

The archive contains the original runtime dependencies and notices, subject to their respective licenses. See the [workstation guide](https://github.com/Liu-Qi-SEU/ssd-vla/blob/main/deployment/README.md) for requirements.
