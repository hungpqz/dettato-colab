# dettato-colab

Notebook Google Colab có giao diện web để chuyển bài hát (mp3, wav, flac, m4a...) thành file MIDI.

[![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hungpqz/dettato-colab/blob/main/dettato_web.ipynb)

## Cách dùng

1. Bấm nút **Open in Colab** ở trên.
2. Chọn **Runtime → Change runtime type → T4 GPU**.
3. Chọn **Runtime → Run all** và chờ giao diện hiện ở cuối trang.
4. Tải file nhạc lên, bấm **Chuyển sang MIDI**, rồi tải file .mid về.

Bật "Tách giọng hát thành track riêng" với bài có lời. Notebook tách giọng bằng Demucs, chuyển từng phần thành nốt, rồi gộp lại vào một file MIDI.

## Giới hạn

- MIDI chỉ chứa nốt nhạc, không có lời hát.
- Nốt giữ thời điểm của bản thu, chưa căn theo phách.
- Nốt có thể nằm nhầm track nhạc cụ.

## Nguồn

- [kobimusic/dettato](https://github.com/kobimusic/dettato) (Apache-2.0)
- [Demucs](https://github.com/adefossez/demucs) (MIT)
