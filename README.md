# Reporting-Machine
A Machine that reports.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Report to me, machine." \
  | uvx reporting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install reporting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
reporting-machine -a multilogue.txt
```
Or:
```bash
reporting-machine multilogue.txt > response.txt
```
Or:
```bash
reporting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import reporting_machine
```
