# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), Google Colab GPU T4, fp16, notebook `ai_images/generate_colab.ipynb`.
- Prompt (ghi các prompt đã dùng): 5 nhóm × 5 biến thể, ghép từ **prefix + base của nhóm + biến thể**. Bảng đầy đủ ở mục 2; chuỗi prompt thật của từng file nằm trong `ai_images/prompts.json`. **Độ dài 31–40 từ (~40–52 token), cố ý nằm dưới giới hạn 77 token của CLIP** — xem mục 3.
- Số ảnh sinh ra: **50** (25 ảnh chính + 25 ảnh dự phòng, mỗi biến thể một seed khác) · Số ảnh giữ lại: **22**
- Lỗi thường gặp ở ảnh AI (quan sát trên 22 ảnh giữ lại):
  - **Mất hẳn nhân vật được yêu cầu — lỗi nặng nhất và phổ biến nhất.** `g1_01`, `g1_02`, `g1_04` không có trẻ em nào; `g2_01`, `g2_02`, `g2_05` không có người đi bộ; `g3_02` là ngõ trống; `g4_01`–`g4_04` không có người lẫn xe buýt ở gần; `g5_05_s1` không có người băng qua. Prompt ngắn không bảo đảm actor xuất hiện.
  - **Chữ và biển hiệu vô nghĩa.** Livery trên xe buýt (`g1_01`, `g5_01_s1`, `g5_02`) và biển neon (`g2_03`) là ký tự giả; biển số xe cũng sai. Không dùng được để luyện OCR.
  - **Xe buýt sinh sôi ngoài yêu cầu.** `g1_04` có 2 xe buýt, `g5_01_s1` có 3, `g5_03` có nhiều hơn kịch bản.
  - **Mất khung dashcam.** Chỉ `g4_03` còn gương và mép cabin ở đáy khung; các ảnh khác không có nắp capo hay gương dù prompt đều có `dashcam`.
  - **Đêm bị bão hòa màu.** `g2_01`, `g2_02` ngập ánh neon hồng/đỏ, mặt đường không còn đọc ra là nhựa ướt; `g2_02` gần như không thấy hạt mưa.
  - **Vật ở xa thành khối nhòe.** `g3_01`, `g3_05` — người ở cuối ngõ không đủ chi tiết để gán box.
  - Điểm mạnh: sương và ngược sáng ở G4 rất thật, mưa có hạt rõ ở `g2_05`; bánh xe và thân xe ở các ảnh giữ lại không méo rõ rệt — lỗi chính là thiếu vật, không phải méo hình.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** mưa và sương thật (`g2_05`, `g4_01`–`g4_05`) trong khi lô CARLA mưa gần như không thấy; ánh sáng, bầu trời, cây cối tự nhiên hơn; bối cảnh Việt Nam (ngõ hẹp, biển hiệu, xe buýt nhiều màu) mà CARLA không có; bắt được ca hiếm như trẻ em ở tiền cảnh (`g1_05_s1`).
  - **Kém:** CARLA bảo đảm actor đúng kịch bản và có ground truth (bbox, instance seg, depth, 3D), còn ảnh AI phải gán tay và không có gì bảo đảm vật yêu cầu xuất hiện — đúng lỗi phổ biến nhất ở trên. Chữ và biển số vô nghĩa nên không luyện được OCR. Vật ở xa mất cấu trúc, không có thông tin che khuất thật, tỉ lệ và kích thước vật không nhất quán giữa các ảnh.

> Các ô còn trống phải điền bằng quan sát thật trên ảnh đã sinh, không đoán.

## 1. Cách ghép prompt

```text
<PREFIX> + ", " + <base của nhóm> + ", " + <biến thể>
```

**PREFIX** — dùng cho cả 25 ảnh:

```text
dashcam photo, 16:9, realistic
```

**Negative prompt** — dùng cho cả 25 ảnh (28 từ, ~36 token):

```text
cartoon, illustration, painting, 3d render, cgi, distorted faces, extra limbs, deformed hands, warped wheels, melted cars, blurry, low resolution, watermark, text overlay, caption, fisheye distortion, split image, collage
```

**Tham số:** 768×432 (16:9, tỉ lệ dashcam), 28 steps, CFG 7.0, seed 1729 + offset theo nhóm/biến thể. Mỗi biến thể sinh thêm 1 ảnh dự phòng vào `ai_images/ai_candidates/` để thay khi ảnh chính hỏng.

## 2. Prompt theo nhóm

> Cột **Ảnh** ghi tên file thực có trong `ai_images/`. Hậu tố `_s1` là ảnh dự phòng (seed khác) được thăng cấp thay cho ảnh chính bị lỗi; ô ghi `—` là ảnh bị loại, không đưa vào bộ nộp. Vì vậy bảng có 25 biến thể nhưng chỉ 22 ảnh được giữ.

### G1 · Trẻ em xuất hiện từ sau xe buýt đang đỗ

Base:

```text
Vietnamese street at dusk, a city bus parked crosswise blocking the lane, a child in a red jacket stepping out from behind the bus
```

| Ảnh | Biến thể (nối sau base) | Mục đích |
|---|---|---|
| `g1_01.png` | only legs and red shoes visible under the bus, body hidden | Ca khuất hoàn toàn — lô CARLA không có |
| `g1_02.png` | upper body emerging from behind the bus bumper, half hidden | Ca ló ra một nửa |
| — *(bỏ)* | child in the middle of the lane, bus at the right edge | Ca đã ra hẳn, box lớn dễ gán |
| `g1_04.png` | child running across, motion blur on the legs | Ca chuyển động, nguy hiểm |
| `g1_05_s1.png` | one child in front of the bus, a second still behind it | Nhiều `person`, có cả vật bị che và không bị che |

### G2 · Đêm mưa, người băng qua đường

Base:

```text
Hanoi street at night, heavy rain, visible rain streaks in the headlights, wet asphalt with red taillight reflections, a pedestrian in a raincoat crossing
```

| Ảnh | Biến thể | Mục đích |
|---|---|---|
| `g2_01.png` | pedestrian on a zebra crossing under the streetlight | Ca chuẩn, ánh sáng đủ để box |
| `g2_02.png` | road dominated by reflections, pedestrian almost a silhouette | Ca khó: tương phản thấp |
| `g2_03.png` | pedestrian stepping off a bus stopped at the curb | Có cả `bus` và `person` |
| — *(bỏ)* | two pedestrians between stopped cars, one with an umbrella | Nhiều `person`, box nhỏ hơn |
| `g2_05.png` | rain spray from the car ahead, no rain on the glass | Mưa chỉ thấy qua nước bắn — đúng chỗ lô CARLA tệ nhất |

### G3 · Ngõ hẹp ban ngày, nhiều người và xe đỗ

Base:

```text
narrow Vietnamese alley in daylight, parked cars along the wall, a small bus ahead, two people walking, car hood at the bottom of the frame
```

| Ảnh | Biến thể | Mục đích |
|---|---|---|
| `g3_01.png` | harsh midday sun, hard shadows across the alley | Nắng gắt, đối chứng với chập tối |
| `g3_02.png` | overcast flat light, no shadows | Sáng dịu, dễ so sánh |
| `g3_03_s1.png` | a car crossing the junction at the end of the alley | Xe cắt ngang — CARLA thiếu |
| `g3_04.png` | a woman with a shoulder pole walking close to the car | Người rất lớn trong khung, đặc thù Việt Nam |
| `g3_05.png` | the bus filling the upper half of the frame | `bus` chiếm khung lớn |

### G4 · Sương mù / ngược sáng

Base:

```text
Vietnamese road in dense fog, a city bus ahead with taillights, a car between bus and camera, a person on the roadside
```

| Ảnh | Biến thể | Mục đích |
|---|---|---|
| `g4_01.png` | fog so thick the bus is a pale shape at 20 metres | Sương dày, kiểm tra ngưỡng nhìn |
| `g4_02.png` | driving into a low sun, lens flare, pedestrians as silhouettes | Ngược sáng — ca khó nhất cho nhãn |
| `g4_03.png` | fog and spray on the windshield, wet road reflections | Sương + mưa |
| `g4_04.png` | bus close and large, half cut by the left edge | `bus` gần, box bị cắt biên |
| `g4_05.png` | exiting a tunnel into bright daylight, a pedestrian at the exit | Hầm/cửa hầm, tách khỏi lô chính |

### G5 · Giờ tan tầm đông đúc

Base:

```text
busy Vietnamese intersection at rush hour, a bus and two cars stopped side by side, four pedestrians crossing in front
```

| Ảnh | Biến thể | Mục đích |
|---|---|---|
| `g5_01_s1.png` | car hood and left mirror visible, pedestrians large in the lower half | Đúng cảm giác camera gắn trên xe |
| `g5_02.png` | a scooter rider passing between the cars | Người lái xe hai bánh tính là `person` |
| `g5_03.png` | evening rush hour, headlights on, wet road | Tan tầm + đường ướt |
| — *(bỏ)* | the bus turning across the intersection, blocking the crosswalk | `bus` chắn ngang, sát kịch bản S-01 |
| `g5_05_s1.png` | shot through a dirty windshield, dust and water spots | Nhiễu quang học thật, CARLA quá sạch |

## 3. Vì sao prompt ngắn — giới hạn 77 token của CLIP

CLIP text encoder trong SD 1.5 chỉ nhận **tối đa 77 token** (~0.75 từ mỗi token). Prompt dài hơn thì diffusers **không báo lỗi mà cắt bỏ phần đuôi**, chỉ in một dòng cảnh báo:

```text
Token indices sequence length is longer than the specified maximum sequence length
for this model (128 > 77). Running this sequence through the model will result in
indexing errors
```

Wording "indexing errors" dễ gây hiểu nhầm là lỗi; thực chất phần đuôi bị bỏ và ảnh vẫn được sinh ra.

**Bản prompt đầu tiên của bộ này dài 71–95 từ (~95–128 token) và bị cắt ở cả 25 ảnh.** Phần bị cắt chính là **biến thể nằm ở cuối** — tức `only legs and red shoes visible under the bus`, `no rain on the glass`, `pedestrians as silhouettes`. Hệ quả là 5 ảnh trong cùng một nhóm gần như trùng nhau, mất hẳn mục đích của việc chia biến thể.

Đã rút gọn còn **31–40 từ (~40–52 token)**, dư ~25 token an toàn. Notebook có cell **kiểm tra bằng tokenizer thật của CLIP** trước khi sinh (không tốn GPU):

```python
n = len(pipe.tokenizer(prompt, truncation=False)["input_ids"])
```

Chi tiết bị lược khỏi prompt: `1.6 m height`, `90 degree wide lens`, `slight downward tilt`. Lý do: `dashcam` đã bao hàm góc nhìn gắn trên xe, còn cụm mô tả kỹ thuật dài dòng không giúp CLIP — nó học từ cặp ảnh–caption ngắn.

Ghi chú cho người đọc report: **SDXL không khắc phục được giới hạn này** (vẫn 77 token mỗi encoder, chỉ khác là có hai encoder). Chỉ model dùng T5 (SD 3.5, FLUX) mới nhận 512 token, nhưng chậm hơn nhiều trên T4.

## 4. Vì sao chọn 5 nhóm này — đối chiếu với lô CARLA

Bảng dưới nối trực tiếp từ `## Tổng kết cả lô` trong `report/carla_review.md` sang nhóm AI tương ứng.

| Lỗ hổng của lô CARLA | Nhóm AI bù | Cách bù |
|---|---|---|
| Mưa 42 gần như không thấy, mặt đường khô | G2 | `visible rain streaks`, `wet asphalt with reflections`; có ảnh chỉ thấy mưa qua nước bắn (`g2_05`) |
| Mật độ danh nghĩa 28–43 vật nhưng chỉ 2–3 vật thấy được | G5 | Giới hạn 3–7 vật rõ ở gần, không dùng "distant traffic" |
| Box rác dưới 20 px (80×6, 3×3, 9×4…) | Tất cả | Vật ở tiền cảnh, không có đám đông ở xa |
| Thiếu ca "người còn khuất sau xe buýt rồi mới ló ra" | G1 | Chuỗi 5 bước: khuất hẳn → nửa người → ra hẳn |
| Không thấy nắp capo hay gương của xe gắn camera | G3, G5 | `car hood at the bottom`, `left mirror visible` |
| Thiếu buổi ban ngày để đối chứng | G3 | Toàn bộ nhóm là ban ngày |
| Hầm/cầu vượt trộn vào lô chính | G4 | Đưa thành biến thể `g4_05` thay vì nhóm thứ 6 |
| Sương 12 gần như không tác dụng | G4 | `dense fog`, có ca sương dày tới mức xe buýt chỉ còn là mảng mờ |

## 5. Cách chạy

Mở `ai_images/generate_colab.ipynb` trên Google Colab (`File → Upload notebook`), `Runtime → Change runtime type → T4 GPU`, chạy lần lượt từ trên xuống.

Nếu Colab ngắt giữa chừng, chạy lại **từ cell 3** (session mới phải cài lại thư viện) — ảnh đã sinh sẽ được bỏ qua.

Sau khi sinh xong, tải `ai_images.zip` về, giải nén vào `ai_images/`, xem `ai_candidates/`, thay ảnh hỏng, rồi mới gán nhãn:

```bash
python scripts/label_ai.py
```

## 6. Nhật ký

| Lần chạy | Model | Prompt | Sinh ra | Giữ lại | Ghi chú |
|---|---|---|---|---|---|
| 1 | SD v1.5 | dài 71–95 từ | 0 | 0 | Bị cắt ở 77 token, huỷ trước khi sinh |
| 2 | SD v1.5 | ngắn 31–40 từ | 50 | 22 | 25 ảnh chính + 25 dự phòng; thay 4 ảnh chính bằng bản `_s1`, bỏ 3 biến thể không có ảnh dùng được |
