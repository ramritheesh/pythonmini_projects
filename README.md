# Python Mini Projects

Collection of **10 standalone Python scripts** spanning OpenCV/MediaPipe computer vision demos, web scraping, QR code generation, file organization, and interactive CLI utilities.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup4-Web%20Scraping-4B8BBE)
![Tests](https://img.shields.io/badge/Automated%20Tests-None-9CA3AF)

---

## Scripts Included

| File | Category | Key Libraries & Functionality |
|---|---|---|
| `gesture_volume_control.py` | Computer Vision | Webcam hand-landmark tracking (`mediapipe` landmarks `4` & `8`) mapped to system volume key events via `pyautogui` |
| `face_reco.py` | Computer Vision | Real-time webcam face bounding boxes using `cv2.CascadeClassifier` and `haarcascade_frontalface_default.xml` |
| `web_scrapper.py` | Web Scraping | Fetches `https://books.toscrape.com/` with `requests` + `BeautifulSoup`, extracting book titles, prices, and ratings into `book.csv` |
| `qr_code_generator.py` | Utility | Generates custom PNG QR codes from user text/URLs via `qrcode` |
| `automate_file_organizor.py` | File Automation | Interactive script sorting `.csv`, `.pdf`, and `.png` files into folders via `os` and `shutil` |
| `rock_paper_scissor_game.py` | CLI Game | Emoji-rendered Rock-Paper-Scissors loop (`random`, helper functions) |
| `dice_rolling_game.py` | CLI Game | Interactive multi-dice simulator tracking roll counts |
| `number_guessing_game.py` | CLI Game | 1–100 guessing game with `ValueError` validation |
| `caluclator.py` | CLI Utility | 4-operation interactive arithmetic calculator script |
| `test.py` | Environment Check | Prints installed `mediapipe.__version__` and checks `hasattr(mp, "solutions")` |

---

## Running Locally

```bash
git clone https://github.com/ramritheesh/pythonmini_projects.git
cd pythonmini_projects

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install pyautogui pillow   # needed for gesture_volume_control.py and qr_code_generator.py
```

Run any script from the repository root (required for `face_reco.py` to locate `haarcascade_frontalface_default.xml`):

```bash
python3 rock_paper_scissor_game.py
python3 web_scrapper.py
python3 face_reco.py
```

---

## Limitations & Notes

- **Dependency & API Caveats:** `requirements.txt` lists `opencv-python`, `mediapipe`, `beautifulsoup4`, `requests`, `qrcode`, and `numpy`, while `pyautogui` and `pillow` must be installed separately; `gesture_volume_control.py` relies on `mp.solutions.hands` (legacy MediaPipe API) plus webcam and OS accessibility/keypress permissions.
- **Known Script Bugs:** `caluclator.py` (`if choice == 'q' or 'Q':`) always evaluates truthy and exits immediately on the first iteration; `automate_file_organizor.py` requires a trailing path separator and `range(0, 2)` creates only `'csv files'` and `'text files'` directories.
- **Asset & Testing Scope:** `linkedn.jpg` is a 450×450 grayscale PNG file; `web_scrapper.py` requires internet access to `books.toscrape.com`; no automated test suite, CI workflow, or repository `LICENSE` file is included (only the Intel header inside `haarcascade_frontalface_default.xml`).

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
- LinkedIn: [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
