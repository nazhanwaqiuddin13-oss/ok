#!/usr/bin/env python3
"""
MP4/video -> C++ header for ST7789 172x320, RGB565, 20 FPS.
Requires: pip install opencv-python
Usage: python video_to_st7789.py input.mp4
Optional: python video_to_st7789.py input.mp4 --fps 20 --width 172 --height 320 --output video_frames.h
"""
import argparse
import cv2
from pathlib import Path

def rgb565(r, g, b):
    return ((r & 0xF8) << 8) | ((g & 0xFC) << 3) | (b >> 3)

def main():
    p = argparse.ArgumentParser()
    p.add_argument("video", help="Input video file, e.g. clip.mp4")
    p.add_argument("--fps", type=float, default=20.0)
    p.add_argument("--width", type=int, default=172)
    p.add_argument("--height", type=int, default=320)
    p.add_argument("--output", default="video_frames.h")
    args = p.parse_args()

    cap = cv2.VideoCapture(args.video)
    if not cap.isOpened():
        raise SystemExit("Tak dapat buka video. Semak nama/path fail.")

    source_fps = cap.get(cv2.CAP_PROP_FPS)
    if not source_fps or source_fps <= 0:
        source_fps = 30.0

    # Sample at requested output FPS using timestamps.
    frame_interval_ms = 1000.0 / args.fps
    next_timestamp_ms = 0.0
    frame_index = 0
    out_path = Path(args.output)

    with out_path.open("w", encoding="utf-8") as f:
        f.write("// Generated video frames: ST7789 RGB565\n")
        f.write("#pragma once\n#include <Arduino.h>\n\n")
        f.write(f"constexpr uint16_t VIDEO_W = {args.width};\n")
        f.write(f"constexpr uint16_t VIDEO_H = {args.height};\n")
        f.write(f"constexpr uint16_t VIDEO_FPS = {int(round(args.fps))};\n")

        while True:
            ok, frame = cap.read()
            if not ok:
                break

            timestamp_ms = cap.get(cv2.CAP_PROP_POS_MSEC)
            if timestamp_ms + 0.5 < next_timestamp_ms:
                continue

            # Resize to exact screen dimensions (stretches image).
            frame = cv2.resize(frame, (args.width, args.height),
                               interpolation=cv2.INTER_AREA)
            frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)

            f.write(f"\nconst uint16_t video_frame_{frame_index}[VIDEO_W * VIDEO_H] PROGMEM = {{\n")
            values = []
            for y in range(args.height):
                for x in range(args.width):
                    r, g, b = map(int, frame[y, x])
                    values.append(f"0x{rgb565(r, g, b):04X}")
                # Write one row at a time to keep memory use modest.
                f.write("  " + ", ".join(values) + ",\n")
                values.clear()
            f.write("};\n")

            frame_index += 1
            next_timestamp_ms += frame_interval_ms

        cap.release()
        f.write("\nconst uint16_t * const video_frames[] PROGMEM = {\n")
        for i in range(frame_index):
            f.write(f"  video_frame_{i},\n")
        f.write("};\n")
        f.write(f"constexpr uint32_t VIDEO_FRAME_COUNT = {frame_index};\n")

    if frame_index == 0:
        out_path.unlink(missing_ok=True)
        raise SystemExit("Tiada frame berjaya dibaca daripada video.")

    raw_bytes = frame_index * args.width * args.height * 2
    print(f"Siap: {out_path.resolve()}")
    print(f"Frame: {frame_index} | FPS: {args.fps:g} | Saiz RGB565 mentah: {raw_bytes/1024/1024:.2f} MiB")
    print("Nota: fail .h teks biasanya jauh lebih besar daripada saiz mentah.")

if __name__ == "__main__":
    main()
