---
title: 'Động học, Odometry và Điều khiển Robot (ros2_control)'
date: 2026-11-03
permalink: /posts/2026/11/dong-hoc-odometry-ros2-control/
tags:
  - ROS 2
  - Kinematics
  - TF2
  - Odometry
  - ros2_control
  - Kalman Filter
  - EKF
  - Sensor Fusion
  - Hardware Interface
---

Chuỗi bài viết chuyên sâu về **Động học (Kinematics)**, **Điều khiển (`ros2_control`)**, **Nội suy vị trí (Odometry)**, **Xác suất & Dung hợp cảm biến (Kalman Filter / EKF)** cho tới **Xây dựng phần cứng Robot thực tế (Hardware Interface & Lifecycle Nodes)**, được biên soạn và thực hành theo lộ trình chuẩn của [Self-Driving and ROS 2 – Learn by Doing! Odometry & Control](https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Odometry-Control).

---

## 1. Mục tiêu

* Nắm vững nền tảng toán học đằng sau chuyển động của robot: phép tịnh tiến, phép quay, ma trận biến đổi đồng nhất và phương trình động học thuận/nghịch của xe vi sai.
* Làm chủ thư viện **`TF2`** và kiến trúc chuẩn công nghiệp **`ros2_control`** để điều khiển robot đồng nhất trên cả môi trường mô phỏng Gazebo lẫn phần cứng thực tế.
* Hiểu sâu bản chất toán học của **Wheel Odometry**, lý thuyết xác suất cho robot (**Probability for Robotics**), tự lập trình bộ lọc **Kalman Filter** (*State Prediction* & *Measurement Update*) và cấu hình **Extended Kalman Filter (EKF)** để khử nhiễu trượt bánh bằng cảm biến IMU.
* Tự tay xây dựng robot thực tế với **ROS 2 Lifecycle Nodes**, giao tiếp Serial/UART với vi điều khiển (điều khiển động cơ PID + Encoder) và viết plugin C++ **Custom `ros2_control` Hardware Interface**.

---

## 2. Các khái niệm cốt lõi (7 Chuyên đề trọng tâm)

### 2.1. Toán học Động học Robot (Kinematics)
* **Translation Vector (Véc-tơ tịnh tiến) & Rotation Vector / Matrix (Ma trận quay):** Biểu diễn vị trí $(x, y, z)$ và hướng của robot trong không gian thông qua góc Euler (*Roll, Pitch, Yaw*) hoặc *Quaternion* $(x, y, z, w)$ để tránh hiện tượng khóa khớp (*Gimbal Lock*).
* **Transformation Matrix (Ma trận biến đổi đồng nhất $4 \times 4$):** Gộp cả phép xoay và phép tịnh tiến vào một ma trận duy nhất để quy đổi tọa độ giữa các hệ quy chiếu khác nhau.
* **Differential Drive Kinematics:** Mô hình toán học dựa trên Tâm quay tức thời (*ICR – Instantaneous Center of Rotation*), liên hệ giữa vận tốc thân xe $(v, \omega)$ với vận tốc góc của 2 bánh chủ động $(\omega_R, \omega_L)$.

### 2.2. Hệ thống Điều khiển Chuẩn Công nghiệp (`ros2_control`)
* Tách biệt hoàn toàn **Phần mềm điều khiển (Controllers)** khỏi **Phần cứng (Hardware)** thông qua `Controller Manager`, `command_interface` và `state_interface`.
* Sử dụng linh hoạt `JointStateBroadcaster`, `JointGroupVelocityController` (`simple_velocity_controller`) và `DiffDriveController`.

### 2.3. Thư viện Biến đổi Tọa độ (`TF2` Library)
* **Static TF2 Broadcaster:** Phát các mối quan hệ hình học cố định giữa các khâu của robot lên `/tf_static`.
* **Dynamic TF2 Broadcaster:** Phát biến đổi tọa độ thay đổi liên tục theo thời gian (như `odom` → `base_footprint`) lên `/tf`.
* **TF2 Listener & Buffer:** Truy vấn ma trận biến đổi giữa hai hệ trục tọa độ bất kỳ trong cây TF tại mọi thời điểm.

### 2.4. Nội suy Vị trí (Odometry)
* **Inverse Kinematics (Động học nghịch):** Dịch lệnh vận tốc mục tiêu `/cmd_vel` $(v, \omega)$ ra vận tốc góc từng bánh xe $(\omega_R, \omega_L)$ để gửi xuống bộ điều khiển động cơ.
* **Wheel Odometry (Động học thuận & Tích phân quỹ đạo):** Đọc sự thay đổi góc quay bánh xe $(\Delta \phi_R, \Delta \phi_L)$ từ Encoder (`/joint_states`), tính quãng đường vi phân $(\Delta s, \Delta \theta)$ và tích phân theo phương pháp *Runge-Kutta* để ước tính tư thế mới $(x, y, \theta)$ của robot.
* **Broadcast Odometry Transform:** Xuất đồng thời gói tin `nav_msgs/msg/Odometry` lên topic `/odom` và phát nhánh TF động `odom` → `base_footprint`.

### 2.5. Xác suất trong Robotics (Probability for Robotics)
* Mọi cảm biến và cơ cấu chấp hành ngoài đời thực đều có nhiễu; bánh xe luôn bị trượt (*Wheel Slip / Drift*) làm sai số Odometry tích lũy tăng dần theo thời gian.
* Trạng thái của robot không phải là một con số tuyệt đối mà được biểu diễn dưới dạng **Phân phối xác suất chuẩn (Gaussian Distribution)** với giá trị kỳ vọng $\mu$ (*Mean*) và phương sai $\sigma^2$ (*Variance* / *Covariance Matrix*).

### 2.6. Dung hợp Cảm biến (Sensor Fusion: IMU, Kalman Filter & EKF)
* **Kalman Filter:** Thuật toán ước lượng tối ưu hoạt động lặp đi lặp lại qua 2 pha:
  1. **State Prediction (Dự đoán trạng thái):** Dùng mô hình chuyển động (Wheel Odometry) để dự đoán vị trí mới, lúc này độ không chắc chắn (phương sai) tăng lên.
  2. **Measurement Update (Cập nhật đo lường):** Dùng số đo từ cảm biến độc lập (**IMU** – vận tốc góc Gyroscope không bị ảnh hưởng bởi trượt bánh) và hệ số **Kalman Gain** để kéo trạng thái dự đoán về sát thực tế, làm giảm phương sai.
* **Extended Kalman Filter (EKF):** Mở rộng bộ lọc Kalman cho hệ phi tuyến 2D/3D thông qua ma trận đạo hàm riêng *Jacobian* (triển khai bằng gói `robot_localization`).

### 2.7. Xây dựng Phần cứng Robot Thực tế (Build Real Robot)
* **ROS 2 Lifecycle Nodes:** Quản lý vòng đời trạng thái chặt chẽ (`Unconfigured`, `Inactive`, `Active`, `Finalized`) cho các tiến trình giao tiếp phần cứng.
* **Custom `ros2_control` Hardware Interface:** Viết plugin C++ kế thừa `hardware_interface::SystemInterface` để đọc xung Encoder và gửi lệnh vận tốc xuống vi điều khiển (ESP32/Arduino chạy vòng lặp PID) qua giao thức UART/Serial.

---

## 3. Danh sách Thực hành (Tutorials)

*(Nhấn vào từng bài để xem hướng dẫn chi tiết, công thức toán học và source code)*

### Phần A: Toán học Động học Robot (Kinematics) & Điều khiển Vận tốc
1. [Tutorial 28: Tiêu chuẩn điều khiển /cmd_vel (Twist, TwistStamped) và Tự viết Node Teleop Bàn phím](/posts/2026/11/ros2-tutorial-28/)
2. [Tutorial 29: Toán học Động học (Kinematics): Translation Vector, Rotation Matrix, Transformation Matrix và Động học xe vi sai](/posts/2026/11/ros2-tutorial-29/)

### Phần B: Hệ thống Điều khiển `ros2_control`
3. [Tutorial 30: Kiến trúc ros2_control và tích hợp Bộ điều khiển (JointGroupVelocityController & DiffDriveController) vào Gazebo](/posts/2026/11/ros2-tutorial-30/)

### Phần C: Thư viện `TF2` (Static & Dynamic Broadcaster, Listener)
4. [Tutorial 31: Lập trình thư viện TF2: Static Broadcaster, Dynamic Broadcaster và TF2 Listener (GetTransform Service)](/posts/2026/11/ros2-tutorial-31/)

### Phần D: Tính toán Odometry (Inverse Kinematics, Wheel Odometry & Broadcast TF)
5. [Tutorial 32: Động học nghịch (Inverse Kinematics): Lập trình simple_controller chuyển đổi /cmd_vel sang vận tốc từng bánh xe](/posts/2026/11/ros2-tutorial-32/)
6. [Tutorial 33: Wheel Odometry & Broadcast Odometry Transform: Đọc /joint_states, tích phân vị trí (x, y, yaw) và phát TF odom -> base_footprint](/posts/2026/11/ros2-tutorial-33/)

### Phần E: Xác suất trong Robotics (Probability for Robotics)
7. [Tutorial 34: Xác suất trong Robotics (Gaussian, Variance, Covariance) và Lập trình noisy_controller mô phỏng sai số trượt bánh (Drift)](/posts/2026/11/ros2-tutorial-34/)

### Phần F: Dung hợp Cảm biến (Sensor Fusion: IMU, Kalman Filter & EKF)
8. [Tutorial 35: Lập trình Bộ lọc Kalman (Kalman Filter): Hiện thực hóa 2 bước State Prediction và Measurement Update kết hợp Encoder + IMU](/posts/2026/11/ros2-tutorial-35/)
9. [Tutorial 36: Extended Kalman Filter (EKF) với robot_localization: Cấu hình ma trận ekf.yaml dung hợp Odometry và IMU tạo /odometry/filtered](/posts/2026/11/ros2-tutorial-36/)

### Phần G: Xây dựng Robot Thực tế (Build Robot: Hardware Interface & Lifecycle Nodes)
10. [Tutorial 37: ROS 2 Lifecycle Nodes (Managed Nodes) và Giao tiếp Serial/UART với Vi điều khiển](/posts/2026/11/ros2-tutorial-37/)
11. [Tutorial 38: Lập trình Firmware Nhúng (ESP32 / Arduino): Đọc xung Encoder, điều khiển tốc độ động cơ DC bằng PID vòng kín và đọc IMU MPU6050](/posts/2026/11/ros2-tutorial-38/)
12. [Tutorial 39: Viết Custom ros2_control Hardware Interface (C++ SystemInterface) và đóng gói real_robot.launch cho Robot thực tế](/posts/2026/11/ros2-tutorial-39/)
