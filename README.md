# Abstracting-Machine
A machine that does abstraction.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Let's abstract from these details, machine!" \
  | uvx abstracting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install abstracting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
abstracting-machine -a multilogue.txt
```
Or:
```bash
abstracting-machine multilogue.txt > response.txt
```
Or:
```bash
abstracting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import abstracting_machine
```
