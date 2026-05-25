# XJ.com Upload Notes

This folder is a clean GitHub-ready copy of Infinite-Canvas-main.

Excluded from the repository:

- python/ bundled runtime
- packages/ offline wheels
- output/
- generated/user image folders under ssets/
- history.json
- get-pip.py

Run on another computer:

`powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python main.py
`

Then open http://127.0.0.1:3000/.
