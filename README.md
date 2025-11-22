python-stats-utils
A small and lightweight Python utility package that provides basic statistical functions, including calculation of **mean** and **median** for numeric lists.
Designed to be simple, readable, and easy to extend for small data-processing tasks.
Features
Compute mean and median accurately
Handles odd and even list lengths
Raises clear errors for empty or invalid input
Tested with pytest
Minimal, clean, and beginner-friendly codeInstallation
Clone the repository:
```bash
git clone https://github.com/<your-username>/python-stats-utils.git
cd python-stats-utils
```
Replace `<your-username>` with your GitHub username.
Usage Example
```python
from stats_utils.core import compute_stats

data = [3, 1, 4, 1, 5, 9]
stats = compute_stats(data)

print("Mean:", stats["mean"])
print("Median:", stats["median"])
```

Expected output:

```
Mean: 3.8333333333333335
Median: 3.5
```
Running Tests
This project uses `pytest` for unit tests.

Install pytest:

```bash
pip install pytest
```

Run the tests:

```bash
pytest
```

Project Structure
```
python-stats-utils/
├── stats_utils/
│   ├── __init__.py
│   └── core.py
├── tests/
│   └── test_core.py
└── README.md
```
Contributing
Contributions and improvements are welcome.
Feel free to submit an issue or open a pull request.
License
This project is released under the MIT License.
