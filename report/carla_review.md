# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: chập tối, trời âm u; **không thấy hạt mưa**, mặt bãi đỗ xám ẩm nhưng không có vũng hay phản chiếu. Xe buýt trắng sọc xanh nằm ngang giữa khung, đầu xe quay phải, chiếm gần nửa chiều rộng. Một người đi bộ băng **từ trái sang phải, phía trước xe buýt** (thân người che lên thân xe). Không thấy xe hay người nào khác; nền có toà nhà gạch đỏ bên trái, nhà trắng bên phải.
- Nhận xét nhãn: 2 box nhìn thấy. `bus` id1 `[224, 73, 579, 242]`, visibility 0.986 — box ôm sát thân xe, chỉ hụt phần bị người che. `person` id3 `[528, 208, 42, 128]`, visibility 1.00 — box sát, đủ cả chân. Mask phủ đúng thân xe và người, không tràn ra mặt đường. Còn **11 `car` và 3 `person` có `bbox_xywh = null`, visibility 0** — có trong scene nhưng bị che hoàn toàn nên không có box.
- Cần cải thiện kịch bản: mưa 42 gần như không hiện — tăng lên khoảng 70 và kiểm tra wetness để thấy hạt mưa cùng phản chiếu trên mặt đường. Thêm ít nhất một xe con trong làn trước camera (8–15 m) vì kịch bản yêu cầu "một xe con phía trước"; 11 xe hiện có đều nằm ngoài tầm nhìn hoặc bị che. Sương 12 không thấy — nếu muốn ca sương phải tăng lên 30–40.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: đêm, đèn đường vàng; xe buýt trắng sọc xanh nằm ngang, đầu xe bên phải, áp sát bức tường đá bên phải. Người đi bộ băng **từ trái sang phải, phía trước xe**, gần đầu xe. Tán cây che một phần thân trước xe buýt. Mặt đường có vệt sáng phản chiếu dưới đèn nhưng **không có hạt mưa**.
- Nhận xét nhãn: `bus` id1 `[96, 52, 659, 271]`, visibility 0.938 — box đúng nhưng thấp hơn các ảnh khác vì tán cây che thân/kính trước; nếu cần box bám phần nhìn thấy chính xác hơn thì nên cắt bỏ vùng cây. `person` id3 `[620, 207, 48, 145]`, visibility 1.00 — sát. Còn **29 `car` và 10 `person` có bbox null, visibility 0**.
- Cần cải thiện kịch bản: mưa chưa hiện dù đặt 42 — tăng và kiểm tra lại tham số wetness. Đặt một xe con phía trước trong cùng làn (kịch bản yêu cầu) thay vì 29 xe nằm ngoài khung. Dời cây khỏi vùng che xe buýt để visibility của `bus` về gần 1.0, giúp box/mask sạch hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: đêm, đèn đường; xe buýt ngang giữa khung, đầu xe bên phải. Người đi bộ băng **từ phải sang trái, phía trước xe**, ở giữa thân xe — ngược chiều với các frame 01, 02. Bên phải có đèn giao thông và toà nhà trắng. Mặt đường hơi bóng nhưng **không thấy hạt mưa**.
- Nhận xét nhãn: `bus` id1 `[133, 75, 569, 240]`, visibility 0.987; `person` id3 `[394, 210, 40, 120]`, visibility 0.999 — cả hai box sát, mask không tràn. Còn **5 `car` có bbox null, visibility 0**.
- Cần cải thiện kịch bản: mưa chưa hiện; thêm một xe con phía trước. Frame này nên giữ làm mẫu hướng băng ngược lại (phải → trái) để bộ dữ liệu không chỉ có một chiều đi bộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: đêm, đèn đường; xe buýt nằm ngang, **một thân cây che mép trái thân xe**. Người đi bộ băng **từ phải sang trái, phía trước xe**, gần bánh sau. Bên phải, trên nhánh đường phía sau, có một xe thể thao đỏ đang chạy. Không thấy hạt mưa; mặt đường khô.
- Nhận xét nhãn: `bus` id1 `[175, 86, 533, 230]`, visibility 0.926 — thấp nhất trong 7 ảnh vì cây che; mask đã bỏ phần bị cây khuất nên vẫn đúng. `person` id3 `[264, 200, 44, 123]`, visibility 1.00. `car` id16 `[774, 227, 129, 39]`, visibility 1.00 — box đúng nhưng vật chỉ 129×39 px và nằm trên đường phía sau, **không phải "xe con phía trước"** như kịch bản. Còn **23 `car` và 11 `person` có bbox null**.
- Cần cải thiện kịch bản: dời cây ra khỏi tầm nhìn xe buýt để `bus` đạt visibility gần 1.0; đặt xe con trong cùng làn trước camera; bật mưa rõ hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: đêm; xe buýt rất lớn, chiếm gần hết nửa trái khung, đầu xe bên phải. Người đi bộ băng **từ trái sang phải, phía trước xe**, ở giữa khung. Bên phải là vỉa hè, chậu hoa và toà nhà. Mặt đường khô, **không thấy mưa**.
- Nhận xét nhãn: `bus` id1 `[20, 25, 713, 316]`, visibility 0.987; `person` id3 `[409, 205, 46, 156]`, visibility 0.999 — sát. **Vấn đề: `car` id4 `[444, 295, 77, 5]`, visibility 0.012** — chỉ còn dải 77×5 px (1,2% nhìn thấy) dưới gầm xe buýt. Đây là box rác dưới ngưỡng ~20×20, nên loại khỏi nhãn hoặc đánh dấu che hoàn toàn. Còn **2 `car`, 7 `person` có bbox null**.
- Cần cải thiện kịch bản: mưa chưa hiện; đặt xe con rõ ràng trong làn trước thay vì để hở một dải 5 px; thêm bước lọc box nhỏ khi xuất nhãn (bỏ vật < 20 px hoặc visibility < 5%).

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: đêm; xe buýt nằm ngang, đầu xe bên phải. Người đi bộ băng **từ trái sang phải, phía trước xe**, gần đầu xe. Bên trái là tường và cột đèn, bên phải là nhà trắng mái đỏ. Mặt đường khô, **không thấy mưa hay phản chiếu**.
- Nhận xét nhãn: `bus` id1 `[180, 69, 628, 255]`, visibility 0.985; `person` id3 `[560, 208, 44, 138]`, visibility 1.00 — sát, mask gọn. Còn **8 `car` và 2 `person` có bbox null**.
- Cần cải thiện kịch bản: mưa chưa hiện; thêm xe con phía trước; bố cục gần giống 04 (xe buýt áp sát tường/nhà) nên đổi vị trí camera hoặc hướng đường để 7 frame không trùng khung.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: đêm; xe buýt nằm ngang giữa khung, đầu xe bên phải. Người đi bộ băng **từ phải sang trái, phía trước xe**. Bên trái có xe thể thao xanh đậm đang chạy, **bị cắt ở mép trái khung**; bên phải là toà nhà gạch đỏ. Không thấy hạt mưa; có vệt đỏ phản chiếu dưới gầm xe buýt.
- Nhận xét nhãn: `bus` id1 `[265, 88, 554, 228]`, visibility 0.986; `person` id3 `[500, 211, 38, 119]`, visibility 1.00 — sát. `car` id12 `[0, 233, 207, 71]`, visibility 0.935 — xe xanh **bị cắt bởi biên trái** (x = 0), box chỉ phủ phần thấy nên thiếu phần đầu xe. `car` id7 `[428, 283, 82, 18]`, visibility 0.183 — chỉ còn 18,3% dưới gầm xe buýt, box 82×18 px. **Không xe nào trong frame đạt visibility 1.0.** Còn **8 `car` và 2 `person` có bbox null**.
- Cần cải thiện kịch bản: đặt xe con phía trước trong cùng làn; tránh để xe bị cắt biên (dời camera hoặc dời xe) vì box thiếu một phần; bật mưa rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: trong hầm, có mưa, người đứng bên cạnh và hướng di chuyển cùng chiều xe bus. Không có người, xe nào khác.
- Nhận xét nhãn: Có 3 nhãn, car, bus, person. Nhãn car occluded, vật thể nhìn rõ < 5 - 10%.
- Cần cải thiện kịch bản: Làm rõ hướng di chuyển của xe bus, người, xe con. Và kịch bản: băng ngang phía trước xe buýt.


## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: chập tối, mưa không rõ, có mây / sương mù, người đứng bên cạnh và hướng di chuyển cùng chiều xe bus. Không có xe, người nào khác.
- Nhận xét nhãn: có hai nhãn, bus và person, box và mask sát vật.
- Cần cải thiện kịch bản:  Làm rõ hướng di chuyển của xe bus, người, xe con. Và kịch bản: băng ngang phía trước xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: chập tối, không mưa, có mây / sương mù, người đứng bên cạnh và hướng di chuyển ngược chiều xe bus. Không có xe, người nào khác.
- Nhận xét nhãn: có hai nhãn, bus và person, box và mask sát vật.
- Cần cải thiện kịch bản: Làm rõ hướng di chuyển của xe bus, người, xe con so với mặt đường. Và kịch bản: băng ngang phía trước xe buýt. (hướng của hai vật thể chính so)

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: chập tối, đèn đường đã bật, mặt đường có vệt phản chiếu đèn nhưng không thấy hạt mưa; xe buýt nằm ngang khung, chiếm gần nửa trái ảnh (x≈157–701), mũi xe hướng sang phải; người đứng ngay trước hông xe buýt, thân nghiêng, đang bước sang phải — đúng thế "băng ngang trước xe buýt"; không có xe con hay người thứ hai nào nhìn thấy; nền là tường gạch, cây khô và toà nhà. So với S-01: đạt cách đặt xe buýt và tư thế người, chưa đạt mưa và mật độ.
- Nhận xét nhãn: 3 object nhưng chỉ 2 có box — bus (id 1, [157,78,544,239], visibility 0.99) và person (id 3, [479,212,38,115], visibility 1.00); cả hai sát vật, box người trùm đủ đầu–chân; object `car` còn lại có `bbox_xywh: null` (bị xe buýt che hoàn toàn) nên không vẽ box — đúng, không cần lọc.
- Cần cải thiện kịch bản: giữ nguyên hướng đặt xe buýt ngang và vị trí người; tăng mưa 42 → 70 để hạt mưa lên hình, và thêm 5–10 xe chạy nền (kịch bản cho tối đa 40 xe nhưng frame này chỉ có 1 xe bị che).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: chập tối, đèn chung cư bên phải bật, mặt đường khô, không thấy hạt mưa; xe buýt áp sát camera, chiếm gần 2/3 bên trái khung (x≈46–726), hông xe nằm ngang; người đi bộ ở mép trái, ngay trước bánh sau, đang bước sang trái; không thấy xe con hay người thứ hai; nền là chung cư có ban công sáng đèn và vỉa hè tối. So với S-01: đạt hướng băng ngang trước xe, nhưng xe buýt gần hơn khoảng 10–12 m mà kịch bản yêu cầu — thân xe che gần hết nửa trái tầm nhìn.
- Nhận xét nhãn: 36 object nhưng chỉ 2 có box — bus (id 1, [46,32,680,302], visibility 0.98) và person (id 3, [242,204,52,146], visibility 1.00); cả hai sát vật; 34 object còn lại (21 car, 14 person) có `bbox_xywh: null` vì bị che hoàn toàn — mật độ đặt vào cảnh cao nhưng mật độ nhìn thấy trên ảnh gần như bằng 0.
- Cần cải thiện kịch bản: giữ hướng băng ngang; đưa xe buýt ra đúng 10–12 m (frame này quá sát) và phân bố 8–10 xe con vào trong khung thay vì để 34 object bị che hoàn toàn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: chập tối, đèn đường và đèn tường bên phải bật, mặt đường ướt có vệt phản chiếu nhưng không thấy hạt mưa; xe buýt nằm ngang giữa khung (x≈242–775), mũi xe sang phải; người bước sang phải ngay trước bánh trước; không thấy xe con hay người thứ hai; nền có dãy nhà bên trái và tường đá sáng đèn bên phải. So với S-01: đạt thế băng ngang, xe buýt hơi gần hơn 10–12 m.
- Nhận xét nhãn: 28 object, 4 có box — bus (id 1, vis 0.99), person (id 3, [513,221,36,113], vis 1.00), car id 17 ([222,235,23,29], vis 0.27, chỉ hở mũi xe sau bánh trước) và car id 2 ([256,284,80,6], vis 0.03, dải cao 6 px). Hai box car này không dùng để học được: id 2 dưới ngưỡng 20 px, id 17 chỉ còn 27% và quá nhỏ — nên lọc cả hai khi train.
- Cần cải thiện kịch bản: giữ bố cục và ánh sáng; đưa xe buýt ra 10–12 m; nếu muốn có xe con làm nhiễu thì đặt xe ở làn đối diện với visibility ≥ 0.5, đừng để car chỉ hở một dải vài px.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: chập tối, đèn đường vàng, mặt đường khô; xe buýt nằm ngang bên trái (x≈130–745), mũi xe sang phải; người bước sang trái ngay trước bánh sau, ngược chiều mũi xe; một xe thể thao màu đỏ ở phía phải khung, thấy gần như toàn bộ thân; nền có tường và cây. So với S-01: đạt người băng ngang trước xe buýt và có thêm xe con — đúng ý "một xe con phía trước".
- Nhận xét nhãn: 33 object, 3 có box — bus (id 1, vis 0.99), person (id 3, [354,208,48,140], vis 1.00), car (id 14, [779,227,181,59], vis 0.97); cả ba box sát vật, box xe đỏ chạm mép phải khung (779–960) nhưng vẫn bao đúng thân xe; 30 object còn lại bbox null.
- Cần cải thiện kịch bản: giữ frame này làm mẫu bố cục; chỉ cần tăng mưa cho mặt đường ướt và thêm một người thứ hai khuất sau đuôi xe buýt đúng như kịch bản mô tả.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: chập tối, đèn đường bật, đường rộng và trống; xe buýt nằm ngang giữa khung (x≈175–739), mũi xe sang phải; người đứng ngay mũi xe, bước sang phải — tức đã băng qua hết thân xe; không thấy xe con hay người khác; nền là tường đá cao bên phải và cây bên trái. So với S-01: đạt hướng băng ngang nhưng người đã ra khỏi vùng che, thiếu đúng ca "đang ló ra từ sau xe buýt" mà kịch bản nhắc.
- Nhận xét nhãn: 43 object, chỉ 2 có box — bus (id 1, vis 0.98) và person (id 3, [650,211,38,122], vis 1.00), đều sát vật; 41 object còn lại (30 car, 12 person) bbox null, nên con số 43 không hề xuất hiện trên ảnh.
- Cần cải thiện kịch bản: dời người lùi lại 2–3 m để còn nửa thân khuất sau xe buýt; thêm 1–2 xe con nhìn thấy được thay vì 41 object bị che hoàn toàn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: chập tối, đèn đường; xe buýt chiếm nửa trái khung (x≈142–771), mũi xe sang phải; người mặc đồ bảo hộ bước sang phải ngay trước bánh sau; người thứ hai đứng trên vỉa hè bên phải, cách xe buýt một khoảng trống, thấy rõ toàn thân; nền có toà nhà cũ bên trái, hàng rào cây và ghế đá bên phải. So với S-01: đạt người băng ngang trước xe và có thêm người thứ hai ngoài vùng che — frame đa dạng hơn phần lớn lô.
- Nhận xét nhãn: 7 object, 3 có box — bus (id 1, vis 0.98), person id 3 ([604,207,48,145], vis 1.00), person id 7 ([759,187,53,187], vis 1.00); box id 7 cao 187 px trùm đủ đầu–chân nhưng rộng hơn thân người về bên phải khoảng 10 px; 4 object còn lại bbox null.
- Cần cải thiện kịch bản: giữ frame này; thêm một người thứ ba bị che nửa thân sau đuôi xe buýt để có ca che khuất từng phần, không chỉ che hoàn toàn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: chập tối, đèn đường; xe buýt nằm gọn trong khung (x≈139–795), mũi xe sang phải; người bước sang trái ngay trước bánh sau; không có xe con hay người khác; nền là tường gạch bên phải và kết cấu thép sơn đỏ bên trái. So với S-01: đạt hướng người trước xe; thân xe nằm trọn khung nên khó xác nhận khoảng cách 10–12 m chỉ từ ảnh.
- Nhận xét nhãn: 3 object, 2 có box — bus (id 1, vis 0.98) và person (id 3, [278,206,53,148], vis 1.00); cả hai sát vật, không có box nhỏ rác; 1 object car bbox null.
- Cần cải thiện kịch bản: giữ bố cục; thêm một xe con phía trước và tăng mưa để mặt đường ướt rõ — frame hiện tại khô và trống.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: chập tối, đèn đường; xe buýt lớn, nằm ngang chiếm phần lớn khung (x≈102–828); người bước sang phải ở khoảng giữa thân xe; không thấy xe con hay người khác; nền có hàng rào trắng bên phải, cây và vạch kẻ mũi tên trên đường. So với S-01: đạt người băng ngang trước xe; xe buýt rất gần nên thân xe chiếm gần hết bề ngang.
- Nhận xét nhãn: 28 object, 2 có box — bus (id 1, vis 0.99) và person (id 3, [530,205,52,163], vis 1.00); box người trùm đủ đầu–chân, sát thân; 26 object còn lại (14 car, 13 person) bbox null.
- Cần cải thiện kịch bản: đưa xe buýt ra 10–12 m để lộ thêm bối cảnh hai bên; thêm xe con và người thứ hai nhìn thấy được — frame này đang phí 26 object bị che hoàn toàn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: chập tối, đèn đường và đèn tín hiệu đỏ, mặt đường ướt phản chiếu rõ; xe buýt nằm ngang giữa khung (x≈215–797); người đứng nghiêng, thấy profile, ngay trước bánh trước — chưa rõ bước đi; hai bên là dãy nhà gạch, giao lộ có cột đèn tín hiệu. So với S-01: đúng vị trí trước xe buýt nhưng người đang đứng yên chứ không băng qua.
- Nhận xét nhãn: 6 object, 2 có box — bus (id 1, vis 0.99) và person (id 3, [501,210,27,126], vis 1.00); box người chỉ rộng 27 px vì chụp nghiêng, vẫn sát thân; 4 object car bbox null.
- Cần cải thiện kịch bản: giữ bối cảnh giao lộ; cho người đi thành chuỗi 2–3 frame liên tiếp thay vì đứng yên một frame; thêm một xe con chờ đèn đỏ trong khung.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: chập tối, dưới gầm cầu vượt, đèn đường và đèn toà nhà; xe buýt nằm ngang bên trái (x≈150–744); người bước sang phải ở mép phải thân xe, gần bánh trước; không thấy xe con hay người khác; nền có cầu vượt phía trên và tường gạch bên phải. So với S-01: đạt hướng băng ngang; bối cảnh gầm cầu là biến thể chấp nhận được của đường phố.
- Nhận xét nhãn: 16 object, 2 có box — bus (id 1, vis 0.99) và person (id 3, [583,209,41,128], vis 1.00); sát vật; 14 object còn lại bbox null.
- Cần cải thiện kịch bản: giữ bối cảnh gầm cầu nhưng tăng mưa để có phản chiếu trên mặt đường; thêm 1–2 xe con trong khung.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: chập tối, đèn đường và kết cấu cầu thép vàng phía trên; xe buýt chiếm nửa phải khung (x≈161–848); người bước sang trái trước bánh sau; bên trái có một xe con màu xanh bị mép khung cắt, chỉ thấy từ thân sau trở đi; nền có toà nhà bên trái và cột điện trắng bên phải. So với S-01: đạt người trước xe; vật bị cắt khung làm xe con chỉ còn một nửa.
- Nhận xét nhãn: 5 object, 3 có box — bus (id 1, vis 0.98), person (id 3, [255,206,54,154], vis 1.00), car id 4 ([49,234,129,77], vis 0.58, bị mép trái cắt); car id 2 có box [307,294,6,2] nhưng visibility 0.00 — 6×2 px, không dùng được, phải lọc.
- Cần cải thiện kịch bản: đặt xe con vào hẳn trong khung (cách mép trái ≥ 100 px) và thêm frame tiếp theo khi người đã qua nửa đường.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: trong hầm/cầu vượt, đèn tuýp trên trần; xe buýt bị trụ bê tông lớn che mất phần giữa, chỉ thấy đầu xe bên phải và đuôi bên trái (visibility 0.86); người bước sang phải ngay trước trụ, thấy toàn thân; nền có tường gạch và dãy cột hầm. So với S-01: đạt ca che khuất mạnh, nhưng trụ bê tông không có trong mô tả S-01 nên frame lệch bối cảnh đường phố.
- Nhận xét nhãn: 21 object, 2 có box — bus (id 1, [230,74,552,249], vis 0.86, mất 14% do trụ che) và person (id 3, [574,208,44,137], vis 1.00); box bus là hình chữ nhật bao phần nhìn thấy, trùm lên vùng trụ — đúng quy ước bbox, còn mask instance mới phản ánh phần khuyết; 19 object bbox null.
- Cần cải thiện kịch bản: giữ trụ làm vật che nhưng dời trụ ra khỏi tâm xe để visibility bus ≥ 0.9; thêm frame người ló ra từ mép trụ — đây mới là ca "xuất hiện từ sau vật che" đúng nghĩa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: chập tối, đèn đường dưới gầm cầu gỗ/thép; xe buýt nằm ngang giữa khung (x≈159–842); người bước sang trái ngay trước bánh trước; không có xe hay người khác; nền có cầu phía trên và toà nhà gạch bên phải. So với S-01: đạt hướng băng ngang trước xe; bố cục gần giống ảnh 17 và 29.
- Nhận xét nhãn: 3 object, 2 có box — bus (id 1, vis 0.98) và person (id 3, [485,206,49,153], vis 1.00); sát vật; 1 object car bbox null. Nhãn sạch, không có box rác.
- Cần cải thiện kịch bản: thêm xe con và mưa thấy được; ghi rõ trong kịch bản là lô có cầu vượt để frame này không bị coi là ngoài bối cảnh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: rất tối, gần như chỉ thấy đèn trần hầm; xe buýt bị cột vuông lớn che gần nửa thân (visibility 0.66), chỉ còn đầu xe bên phải và một mảng nhỏ đuôi bên trái; người đứng sát mép cột, gần như hoà vào bóng tối. So với S-01: không đạt về ánh sáng — kịch bản yêu cầu chập tối có đèn, không phải hầm tối; xe buýt mất hơn 1/3 diện tích.
- Nhận xét nhãn: 3 object, 2 có box — bus (id 1, [109,59,628,274], vis 0.66) và person (id 3, [304,207,53,150], vis 1.00); box bus trùm qua cột, đúng quy ước; box người đúng hình học nhưng tương phản quá thấp nên không kiểm được bằng mắt — đây là ca nhãn đúng mà ảnh vẫn khó dùng.
- Cần cải thiện kịch bản: tăng độ sáng hầm để người còn phân biệt được ở 10–15 m; nếu vẫn muốn giữ độ tối này thì tách thành ca low-light riêng, không trộn vào tập train chính.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: chập tối, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa; xe buýt nằm ngang bên trái (x≈145–692); người đi trên vạch sang đường (zebra) ngay trước bánh trước, bước sang phải; một xe con màu đỏ phía sau xe buýt chỉ hở phần đuôi; nền có nhà mái đỏ và cây. So với S-01: frame khớp nhất trong nhóm 11–30 — người đi đúng vạch sang đường trước xe buýt.
- Nhận xét nhãn: 17 object, 4 có box — bus (id 1, vis 0.99), person (id 3, [538,211,33,117], vis 1.00), car id 6 ([664,235,57,36], vis 0.46, nửa xe sau bus) và car id 2 ([294,283,3,3], vis 0.00 — 3×3 px, phải lọc); box người hẹp 33 px vì thấy nghiêng.
- Cần cải thiện kịch bản: giữ frame này làm chuẩn về bố cục; thêm 2–3 xe con rõ hơn ở làn đối diện để có mật độ, và giữ nguyên vạch sang đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: chập tối, đèn dưới gầm cầu thép vàng; xe buýt nằm ngang giữa khung (x≈211–865); người bước sang trái trước bánh sau; không thấy xe con hay người khác; nền có dầm thép phía trên và tường gạch đỏ bên phải. So với S-01: đạt hướng băng ngang.
- Nhận xét nhãn: 7 object, 3 có box — bus (id 1, vis 0.99), person (id 3, [482,209,48,146], vis 1.00), car id 4 ([113,230,9,4], vis 1.00); box car chỉ 9×4 px, tuy visibility 1.00 nhưng không dùng được — nên lọc; 4 object còn lại bbox null.
- Cần cải thiện kịch bản: lọc box dưới 20 px; thay object 9×4 px bằng một xe con thật trong khung.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: rất tối, chỉ có một đèn đường phía trên; xe buýt bị khối tường/bóng tối bên trái che mất đuôi (visibility 0.80); người đi trước bánh sau nhưng gần như không phân biệt được với nền đen, chỉ thấy khi phóng to; nền là tường đá bên phải. So với S-01: sai về ánh sáng — chập tối có đèn đường, không phải tối đen; ảnh gần như không dùng được để huấn luyện nhận người.
- Nhận xét nhãn: 14 object, 2 có box — bus (id 1, [342,78,492,243], vis 0.80) và person (id 3, [383,209,29,131], vis 1.00); nhãn đúng hình học nhưng box người không kiểm được bằng mắt vì tương phản quá thấp.
- Cần cải thiện kịch bản: tăng cường đèn đường để người còn phân biệt được ở 10–15 m; nếu giữ frame này thì xếp vào ca low-light riêng và không trộn vào tập train chính.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: chập tối, đèn đường và đèn chung cư sáng; xe buýt nằm ngang bên trái khung (x≈97–767); người thứ nhất bước sang phải ngay trước bánh trước; người thứ hai đứng trên vỉa hè sát mép phải, chỉ còn một phần thân trong khung; nền là chung cư cao tầng. So với S-01: đạt người trước xe và có thêm người ngoài vùng che.
- Nhận xét nhãn: 38 object, 3 có box — bus (id 1, vis 0.98), person id 3 ([665,206,53,152], vis 1.00), person id 29 ([904,207,40,92], vis 1.00); box id 29 sát mép phải (904–944), chỉ còn nửa người — giữ được nhưng nên đánh dấu là vật bị cắt khung; 35 object còn lại bbox null.
- Cần cải thiện kịch bản: dời người thứ hai vào trong khung (cách mép ≥ 60 px); thêm xe con để frame có đủ cả ba lớp, hiện chỉ có bus và person.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: chập tối, đèn đường và đèn tín hiệu; xe buýt nằm ngang giữa khung (x≈227–825); người bước sang trái ngay trước bánh sau; không thấy xe con hay người khác; nền có cây ở bên trái và toà nhà bên phải. So với S-01: đạt hướng băng ngang; bố cục gần trùng ảnh 23.
- Nhận xét nhãn: 12 object, 2 có box — bus (id 1, vis 0.98) và person (id 3, [404,209,40,131], vis 1.00); sát vật; 10 object bbox null.
- Cần cải thiện kịch bản: đa dạng hoá góc camera hoặc khoảng cách xe buýt — frame này trùng bố cục với 23 và 17; thêm xe con để có lớp car.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: chập tối, đèn tường chiếu sáng mảng tường đá bên phải; xe buýt nằm ngang, mũi xe sang phải (x≈275–814); người bước sang trái trước bánh trước; không thấy xe con hay người khác; nền là tường đá và bụi cây. So với S-01: đạt hướng băng ngang.
- Nhận xét nhãn: 37 object, 2 có box — bus (id 1, vis 0.98) và person (id 3, [599,211,38,117], vis 1.00); car id 2 có box [295,278,81,11], vis 0.09 — dải cao 11 px dưới gầm xe, nên lọc; 34 object còn lại bbox null.
- Cần cải thiện kịch bản: lọc box car id 2; thêm xe con rõ và người thứ hai khuất sau xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) mưa gần như không thấy — rain 42 chỉ để lại mặt đường hơi ướt ở ảnh 13, 19, 25, còn lại khô ráo và không có hạt mưa trong khung; (2) mật độ danh nghĩa cao nhưng mật độ nhìn thấy rất thấp — ảnh 12, 13, 15, 18, 28, 30 có 28–43 object, trong đó 24–41 object bbox null, mỗi ảnh chỉ thấy 2–3 vật; (3) box rác từ vật quá nhỏ — ảnh 13 (80×6), 21 (6×2), 25 (3×3), 26 (9×4), 30 (81×11), nhãn đúng hình học nhưng không dùng để huấn luyện được.
- Tình huống còn thiếu: người còn khuất sau xe buýt rồi mới ló ra — đa số frame người đã đứng trước thân xe, chỉ ảnh 22 và 24 có che mạnh nhưng bằng trụ/hầm chứ không phải bằng xe buýt; mưa có hạt và phản chiếu rõ trên mặt đường; xe con chạy cùng làn hoặc cắt ngang; không frame nào thấy nắp capo hay gương của xe gắn camera dù SCENARIO ghi camera gắn trên xe; thiếu buổi ban ngày để đối chứng.
- Đề xuất kịch bản cho lần chạy sau: nâng rain 42 → 70–85 và bật hiệu ứng hạt mưa; giới hạn actor ngoài vùng nhìn, mục tiêu mỗi frame có 8–12 vật với bbox khác null; lọc tự động box dưới 20 px; sinh chuỗi frame theo thời gian (người từ sau đuôi xe buýt → ló ra → qua đường) thay vì mỗi frame độc lập; đa dạng camera (pitch −2° và −8°) và thêm một buổi ban ngày; tách hầm/cầu vượt thành nhóm riêng thay vì trộn vào lô chính.
