# README.md

Here's a complete README for your steganography project:

# Image Steganography Tool

A simple Rust-based steganography tool that hides both text messages and secret images inside cover images using LSB (Least Significant Bit) encoding.

## Features

- Embed a secret image inside a cover image
- Embed text message along with the image
- Extract hidden text and image from stego images
- Minimal visual distortion to cover image
- No external steganography library dependencies

## Requirements

- Rust (2021 edition or later)
- Cargo

## Project Structure

```
stego-test/
├── Cargo.toml          # Dependencies
├── src/
│   └── main.rs         # Main steganography implementation
├── images/
│   ├── cover.jpg       # Large cover image (provided by you)
│   ├── secret.jpg      # Secret image to hide (provided by you)
│   └── stego.png       # Output stego image (generated)
└── output/
    └── extracted.png   # Extracted secret image (generated)
```

## Setup

1. **Create the project** (if not already created):
   ```
   cargo new stego-test --bin
   cd stego-test
   ```

2. **Add your images**:
   - Place a large image as `images/cover.jpg` (e.g., 1920x1080 or larger)
   - Place your secret image as `images/secret.jpg` (smaller than cover)
   - **Important**: Cover image should be at least 12x larger in pixel count than secret image

3. **Build the project**:
   ```
   cargo build
   ```

## Usage

### Run the program:
```
cargo run
```

This will:
1. Embed the text "Hello" and `secret.jpg` into `cover.jpg`
2. Save the result as `images/stego.png`
3. Extract the hidden text and image
4. Save extracted image to `output/extracted.png`

### Customize the hidden text:

Edit `src/main.rs` and change this line:
```
let secret_text = "Hello";
```
to any text you want to hide.

### Change image paths:

Modify these variables in `main()`:
```
let cover_path = "images/cover.jpg";
let secret_path = "images/secret.jpg";
let stego_path = "images/stego.png";
let extract_path = "output/extracted.png";
```

## How It Works

1. **Text Encoding**: Text is stored in the first few pixels using 4-bit nibbles in the LSBs
2. **Dimension Storage**: Secret image dimensions are encoded next
3. **Image Encoding**: Each secret pixel uses 12 cover pixels, storing all 8 bits of RGB data across LSBs
4. **Decoding**: Reverses the process to extract text and reconstruct the secret image perfectly

## Output

```
✅ Encoded text and image into images/stego.png
✅ Extracted text: "Hello"
✅ Extracted image to output/extracted.png
```

## Notes

- Always save stego images as PNG (lossless format) to preserve hidden data
- JPG compression will destroy the hidden information
- The cover image must be significantly larger than the secret image
- Extracted secret image will be an exact replica of the original

## Dependencies

- `image = "0.24"` - Image processing library

## License
