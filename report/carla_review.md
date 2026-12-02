# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; nhận xét đối chiếu trực tiếp với dữ liệu ảnh và overlay nhãn.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [224, 73, 579, 242], người đi bộ nhìn thấy: tọa độ giữa, box [528, 208, 42, 128], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 14 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [96, 52, 659, 271], người đi bộ nhìn thấy: tọa độ bên phải, box [620, 207, 48, 145], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 39 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [133, 75, 569, 240], người đi bộ nhìn thấy: tọa độ giữa, box [394, 210, 40, 120], visibility 0.999; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 5 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [175, 86, 533, 230], người đi bộ nhìn thấy: tọa độ bên trái, box [264, 200, 44, 123], visibility 1.000; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 34 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [20, 25, 713, 316], người đi bộ nhìn thấy: tọa độ giữa, box [409, 205, 46, 156], visibility 0.999; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 9 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [180, 69, 628, 255], người đi bộ nhìn thấy: tọa độ giữa, box [560, 208, 44, 138], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 10 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [265, 88, 554, 228], người đi bộ nhìn thấy: tọa độ giữa, box [500, 211, 38, 119], visibility 1.000; có 2 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 10 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 2 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [190, 68, 606, 260], người đi bộ nhìn thấy: tọa độ bên trái, box [272, 208, 49, 138], visibility 1.000; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 18 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [107, 52, 614, 275], người đi bộ nhìn thấy: tọa độ giữa, box [506, 209, 43, 133], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 6 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [122, 67, 604, 255], người đi bộ nhìn thấy: tọa độ giữa, box [318, 210, 45, 129], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 3 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [157, 78, 544, 239], người đi bộ nhìn thấy: tọa độ giữa, box [479, 212, 38, 115], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 1 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [46, 32, 680, 302], người đi bộ nhìn thấy: tọa độ bên trái, box [242, 204, 52, 146], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 34 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [242, 94, 533, 216], người đi bộ nhìn thấy: tọa độ giữa, box [513, 221, 36, 113], visibility 1.000; có 2 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 24 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 2 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [130, 66, 615, 263], người đi bộ nhìn thấy: tọa độ giữa, box [354, 208, 48, 140], visibility 1.000; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 30 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [175, 86, 564, 230], người đi bộ nhìn thấy: tọa độ bên phải, box [650, 211, 38, 122], visibility 0.999; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 41 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [142, 61, 629, 271], người đi bộ nhìn thấy: tọa độ giữa, box [604, 207, 48, 145], visibility 0.999; tọa độ bên phải, box [759, 187, 53, 187], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 4 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [139, 39, 656, 298], người đi bộ nhìn thấy: tọa độ bên trái, box [278, 206, 53, 148], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 1 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [102, 46, 726, 292], người đi bộ nhìn thấy: tọa độ giữa, box [530, 205, 52, 163], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 26 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [215, 80, 582, 237], người đi bộ nhìn thấy: tọa độ giữa, box [501, 210, 27, 126], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 4 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [150, 63, 594, 258], người đi bộ nhìn thấy: tọa độ giữa, box [583, 209, 41, 128], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 14 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [161, 60, 687, 271], người đi bộ nhìn thấy: tọa độ bên trái, box [255, 206, 54, 154], visibility 1.000; có 2 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 1 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 2 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [230, 74, 552, 249], người đi bộ nhìn thấy: tọa độ giữa, box [574, 208, 44, 137], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 19 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [159, 51, 683, 282], người đi bộ nhìn thấy: tọa độ giữa, box [485, 206, 49, 153], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 1 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [109, 59, 628, 274], người đi bộ nhìn thấy: tọa độ giữa, box [304, 207, 53, 150], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 1 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [145, 69, 547, 248], người đi bộ nhìn thấy: tọa độ giữa, box [538, 211, 33, 117], visibility 1.000; có 2 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 13 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 2 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [211, 52, 654, 279], người đi bộ nhìn thấy: tọa độ giữa, box [482, 209, 48, 146], visibility 1.000; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 4 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [342, 78, 492, 243], người đi bộ nhìn thấy: tọa độ giữa, box [383, 209, 29, 131], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 12 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [97, 61, 670, 274], người đi bộ nhìn thấy: tọa độ bên phải, box [665, 206, 53, 152], visibility 1.000; tọa độ bên phải, box [904, 207, 40, 92], visibility 0.999; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 35 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [227, 75, 598, 245], người đi bộ nhìn thấy: tọa độ giữa, box [404, 209, 40, 131], visibility 1.000; có 0 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 10 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 0 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Buổi đêm/tối, chủ yếu đường ướt; xe buýt được đặt gần tầm nhìn với tọa độ giữa, box [275, 89, 539, 226], người đi bộ nhìn thấy: tọa độ giữa, box [599, 211, 38, 117], visibility 1.000; có 1 xe con nhìn thấy. Nhìn chung khớp kịch bản S-01 nhưng cơ sở che khuất và đa dạng phương tiện còn lặp lại. Có 34 instance chỉ xuất hiện trong mask nhưng không có bbox/visibility dương.
- Nhận xét nhãn: Bus có box bao sát phần nhìn thấy. Người đi bộ được đánh dấu rõ; box nên giữ nếu visibility đủ. 1 xe con có bbox dương; instance ở 0 visibility nên là vật bị che hoàn toàn và không nên tạo box giả.
- Cần cải thiện kịch bản: Giữ framing nhưng tăng 10–15% độ mưa/thấp ánh sáng và xen kẽ vị trí người ở mép buýt để tăng độ đa dạng ca.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) xe buýt chiếm phần lớn vùng trước thậm chí che người đi bộ, (2) ánh sáng và nền đường trong nhiều frame có cấu trúc lặp lại, (3) nhiều instance xe con/người nằm ngoài tầm nhìn hoặc visibility bằng 0, làm phân phối box dương mất cân bằng.
- Tình huống còn thiếu: người ló ra nhanh từ sau buýt đang đỗ, đứa trẻ/đại lượng thấp, người ở nhiều hướng băng qua, xe buýt ở góc nghiêng khác, mưa nặng hơn và phản xạ mạnh trên mặt đường.
- Đề xuất kịch bản cho lần chạy sau: seed mới + 3 nhóm góc buýt (gần như ngang, nghiêng, đỗ sát lề); vòng chạy thêm frame theo chuỗi che–lộ; tăng người đi bộ ở mép ngoài và bố trí 20–40 xe với nhiều mức che khuất; giữ rain 42–70, fog 12–25, sun −12° đến −5° và camera FOV 90° để phủ đêm mưa thực tế hơn.
