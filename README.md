# HEIC to JPEG Converter

A simple Windows desktop application for converting **HEIC** and **HEIF** images into **JPEG (.jpg)** files.

I built this project while learning Python. I wanted a way to open photos shared from an iPhone because my computer and mobile devices could not always view the HEIC files. My senior also helped me understand parts of the development process.

## Demo

Here is a GIF showing the application:

![HEIC to JPEG Converter demo]([https://github.com/user-attachments/assets/ea7301cf-21b0-4865-a327-186eff3f609d](https://github-production-user-asset-6210df.s3.amazonaws.com/263046192/717703565-ea7301cf-21b0-4865-a327-186eff3f609d.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20261129%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261129T143901Z&X-Amz-Expires=300&X-Amz-Signature=df661c43424cf0469fd7d060065f37f4b21400beb4333c0c21e1a3fa9def0fcf&X-Amz-SignedHeaders=host&response-content-type=video%2Fmp4))

## Features

- Convert HEIC and HEIF images into JPEG files.
- Select multiple images for conversion.
- Rename selected files before converting them.
- Choose the folder where converted images will be saved.
- Remove files from the selection before conversion.
- Choose how to handle duplicate output filenames.
- Save JPEG files using maximum-quality settings.

## Requirements

### Using the Windows executable

- A Windows computer.
- No separate Python installation is needed when using the packaged executable.

### Running from source

- Python
- The project's required Python packages: `customtkinter`, `Pillow`, and `pillow-heif`

## Installation

### Option 1: Download the executable (recommended)

1. Open the [GitHub Releases page](https://github.com/lamsaldipson/HEIC-TO-JPG/releases).
2. Open the latest release.
3. Download the `.exe` file attached to that release.
4. Save it to a folder on your computer.
5. Double-click the downloaded executable to launch the application.

### Option 2: Run the project from source

1. Install Python if it is not already installed.
2. Clone or download this repository.
3. Open a terminal in the project folder.
4. Install the required packages:

   ```bash
   python -m pip install customtkinter pillow pillow-heif
   ```

5. Run the application:

   ```bash
   python main.py
   ```

## How to Use

1. **Open the application.** Launch the downloaded `.exe` file, or run `python main.py` from the project folder.
2. **Select your images.** Add the HEIC or HEIF files you want to convert. You can select multiple files.
3. **Make changes if needed.** Rename files or remove any unwanted files from the selection.
4. **Start conversion.** Click the Convert button.
5. **Choose the destination.** When prompted, select the folder where you want the JPEG files saved.
6. **Handle duplicate filenames.** If an output file already exists, choose the available option that fits what you want to do.
7. **Check the destination folder.** Your converted JPEG files will be saved there.

## Screenshots

The screenshots below show the project and its download/use process.

### 1. Screenshot

<img width="948" height="689" alt="Project screenshot 1" src="https://github.com/user-attachments/assets/9a416e52-df1b-47b3-95b2-5f79c5bcb5ea" />

### 2. Screenshot

<img width="922" height="294" alt="Project screenshot 2" src="https://github.com/user-attachments/assets/dbf8e5c4-8202-4388-bc5a-649eff747645" />

### 3. Screenshot

<img width="512" height="411" alt="Project screenshot 3" src="https://github.com/user-attachments/assets/e00f3013-ad6a-40ad-80da-7bf4600ecf99" />

### 4. Screenshot

<img width="374" height="557" alt="Project screenshot 4" src="https://github.com/user-attachments/assets/05893f33-6f73-4882-b72d-d1096fd6f9c4" />

### 5. Screenshot

<img width="391" height="540" alt="Project screenshot 5" src="https://github.com/user-attachments/assets/2d5e229b-f489-4ca3-af0c-963002eb3fbd" />

## How It Was Made

This project was made using Python. I worked on it while learning the language so I could practise what I had learned. My senior also helped me understand parts of the project.

## AI Disclosure

AI was used to help package the Python application into a Windows `.exe` file.

## Repository

[View the project on GitHub](https://github.com/lamsaldipson/HEIC-TO-JPG)
