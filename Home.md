## Who writes the agent’s operations manual?

Atlas Opsbook lets a coding agent keep a project procedure across sessions, cite the incident that prompted it, and test the circumstances in which it should apply. The design paper explains the method, the authority the manual carries and the evidence needed for a claim about improvement. [Read the whitepaper](https://github.com/Albertito-AI/atlas-opsbook/blob/main/docs/WHITEPAPER.md).

### An instructive mistake

A ZIP can pass an integrity test while stripping executable permissions from the scripts inside it. We encountered that fault in our own first combined release. The publishing agent wrote a rule requiring the completed ZIP to reproduce the upstream Git tree. The revised packer checks both original trees, including permissions. The incident, written rule and generated manual are available together. [Inspect the launch lesson](https://github.com/Albertito-AI/atlas-opsbook/tree/main/examples/launch-lesson).

### Try the method

[Open the interactive casebook](https://www.alberttansinhon.com/atlas-opsbook/) to compare an empty manual, an overbroad draft and a narrower rule. The [operator guide](https://github.com/Albertito-AI/atlas-opsbook/blob/main/docs/OPERATING.md) explains how to give a real project its own manual. The [integration notes](https://github.com/Albertito-AI/atlas-opsbook/blob/main/docs/PSTACK.md) identify what runs locally and what requires Lauren Tan’s original pstack host.

### What remains to be measured

Case replay can establish whether an instruction adds the correct check under specified conditions. Comparative model quality, operator time and costs require matched tasks across independent repositories and model runs. The [verification record](https://github.com/Albertito-AI/atlas-opsbook/blob/main/docs/VERIFICATION.md) separates those questions from the checks already run.