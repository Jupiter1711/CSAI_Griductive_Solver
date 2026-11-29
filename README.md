# Griductive Solver

Đồ án 2 môn Cơ sở Trí tuệ Nhân tạo (CSC14003), VNU-HCMUS. Chương trình gồm
giao diện Pygame để chơi Griductive và một tác tử logic giải màn chơi bằng
CNF và bộ giải SAT DPLL tự cài đặt.

| MSSV | Họ và tên |
|---|---|
| 25122002 | Nguyễn Huỳnh Hải Long |
| 25122011 | Ngô Quang Minh |
| 25122028 | Võ Tấn Lợi |
| 25122041 | Hồ Trần Quốc Thắng |
| 25122045 | Nguyễn Lê Khánh Toàn |

## Yêu cầu

- Python 3.11
- Thư viện trong `requirements.txt`

## Cài đặt

Mở terminal tại thư mục chứa `main.py`:

```bash
# Windows (PowerShell)
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1

# Linux / macOS
python3.11 -m venv venv
source venv/bin/activate

# Cả hai hệ điều hành
pip install -r requirements.txt
```

## Chạy game

```bash
python main.py                                # mở danh sách màn trong puzzles/
python main.py --puzzle puzzles/4x4-01.json   # mở thẳng một màn
```

| Phím | Chức năng |
|---|---|
| Mũi tên | Chọn ô |
| `I` / `C` | Kết luận Innocent / Criminal |
| `H` | Gợi ý một ô chứng minh được |
| `A` | Tự giải bằng tác tử logic |
| `R` | Chơi lại màn hiện tại |
| `L` | Mở danh sách màn |

## Cấu trúc thư mục

```text
main.py            điểm vào: GUI hoặc benchmark
griductive/
  models.py        kiểu dữ liệu chung (ô, manh mối, trạng thái)
  regions.py       vùng manh mối trên lưới
  puzzle_io.py     đọc màn chơi từ JSON
  encoder.py       mã hóa manh mối thành CNF
  solver.py        bộ giải SAT DPLL
  evaluator.py     kiểm tra đáp án trực tiếp trên manh mối
  validation.py    kiểm tra màn có nghiệm duy nhất
  engine.py        Game Engine, giữ đáp án và chấm phán quyết
  agent/           tác tử suy diễn và vòng lặp giải
  gui/             giao diện Pygame
  benchmark.py     chạy thực nghiệm và xuất CSV
puzzles/           10 màn chính thức (3x3, 4x4, 5x5)
data/              các phiên bản màn tham khảo
assets/            ảnh nhân vật và font chữ
tests/             kiểm thử pytest
```

Ảnh nhân vật lấy từ [Dragon Ball API](https://dragonball-api.com/).
Nhân vật Dragon Ball © Akira Toriyama / Bird Studio, Shueisha, Toei Animation.
