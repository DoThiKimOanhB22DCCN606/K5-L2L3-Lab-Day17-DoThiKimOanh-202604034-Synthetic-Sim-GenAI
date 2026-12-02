# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 provenance cho bộ fallback G1; 17 ảnh còn lại được tạo theo pipeline procedural dashcam để hoàn thiện G2–G5 trong môi trường không có GPU.
- Prompt (ghi các prompt đã dùng):
  - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 25    Số ảnh giữ lại: 25
- Phân bố: G1 5 ảnh, G2 5 ảnh, G3 5 ảnh, G4 5 ảnh, G5 5 ảnh.
- Lỗi thường gặp ở ảnh AI: G1 có thể có hình người/xe không tự nhiên ở một số candidate; G2–G5 là ảnh mô phỏng cú cảnh, không thay thế ảnh chụp thật.
- So với ảnh CARLA, ảnh AI hơn ở bối cảnh Việt Nam và đa dạng tình huống thiếu, nhưng kém về độ chân thực, vật thể 3D và noise cảm biến so với CARLA. Nên dùng làm bù dữ liệu edge-case thay vì thay thế hoàn toàn render mô phỏng.
