# QR Scanner — Optical Inventory & Picking Engine

QR Scanner is a real-time optical inventory tracking and pick-to-light system for inventory. It combines computer-vision Data Matrix decoding, camera-to-projector homography calibration, CRM synchronization, and a Flask web dashboard.

## Features

- **Real-Time Data Matrix Detection** (`scanner.py`): Uses OpenCV dual Otsu thresholding to locate candidate regions of interest (ROIs) and `zxing-cpp` with a multi-threaded worker pool to decode Data Matrix barcodes from a live camera feed.
- **Projector Pick-to-Light** (`app.py`, `calibration.py`): Maps camera coordinates to a secondary 1080p projector display using a 4-point perspective homography (`calibration.json`) to visually highlight requested stock items directly on the physical workspace.
- **CRM Sync & Filtering** (`inventory_manager.py`): Periodically syncs `on_hand` diamond inventory from the DiamDash CRM API, normalizes grades and attributes, caches records locally in `inventory_cache.json`, and supports multi-attribute filtering (shape, carat, color, clarity, cut, etc.).
- **Reconciliation & Presence History** (`history_logger.py`): Tracks `ENTER` and `LEAVE` events for detected codes in daily JSONL logs (`logs/history_YYYY-MM-DD.jsonl`) with a 5-second debounce filter, and provides inventory reconciliation reports.
- **Authentication & Role Management** (`auth_manager.py`): Session-based login with CSRF protection, rate-limited auth endpoints, and `admin`/`operator` user management stored in `users.json`.
- **Label Generator** (`Single_Code_Generator.py`): Standalone script to generate 300 DPI PNG Data Matrix labels encoding a Stock ID with formatted diamond metadata.

## Project Structure

```text
.
├── app.py                     # Flask server, vision/projector/sync threads, API routes
├── scanner.py                 # Data Matrix ROI detection & zxing-cpp decoding
├── calibration.py             # 4-point homography calibration & coordinate mapping
├── inventory_manager.py       # DiamDash CRM sync, local cache, and filtering
├── auth_manager.py            # User authentication and password hashing
├── history_logger.py          # Daily JSONL ENTER/LEAVE event logging
├── Single_Code_Generator.py   # Printable Data Matrix label generator
├── templates/                 # HTML templates (index.html, login.html, partials/)
├── static/                    # Frontend CSS and JavaScript assets
├── pyproject.toml             # Project metadata and dependencies
└── .python-version            # Python 3.13
```

## Requirements

- Python **3.13+**
- [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip`
- A connected camera (index `0` by default) and an optional secondary display/projector for pick-to-light projection.

### Dependencies

- `flask`
- `zxing-cpp`
- `numpy`
- `opencv-python`
- `pillow>=13.0.0`
- `dotenv>=0.9.9`

## Setup & Installation

1. **Install dependencies** using `uv`:

   ```bash
   uv sync
   ```

2. **Configure environment variables** in `.env`:

   | Variable | Description | Default |
   | --- | --- | --- |
   | `SECRET_KEY` | Flask session secret key | Random 32-byte key on startup |
   | `SESSION_COOKIE_SECURE` | Set `true` when serving over HTTPS | `false` |
   | `PORT` | Web server port | `5000` |
   | `DIAMDASH_API_URL` | CRM API endpoint | — |
   | `DIAMDASH_TOKEN` | CRM Bearer token | — |
   | `LUXE_ADMIN_USER` | Initial admin username (if `users.json` is absent) | `admin` |
   | `LUXE_ADMIN_PASS` | Initial admin password (if `users.json` is absent) | Auto-generated |
   | `PROJECTOR_WIDTH` | Projector display width in pixels | `1920` |
   | `PROJECTOR_HEIGHT` | Projector display height in pixels | `1080` |
   | `PROJECTOR_X_OFFSET` | Horizontal offset for the second display | `1920` |
   | `PROJECTOR_Y_OFFSET` | Vertical offset for the second display | `0` |

## Running the Application

Start the Flask server and background vision/projector/sync threads:

```bash
uv run python app.py
```

The web interface will be available at `http://localhost:5000` (or the configured `PORT`).

## Generating Labels

Use `Single_Code_Generator.py` to generate a printable Data Matrix PNG label for a single Stock ID. Run with `--help` to see available options:

```bash
uv run python Single_Code_Generator.py --help
```

