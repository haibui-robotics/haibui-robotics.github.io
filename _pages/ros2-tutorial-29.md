---
layout: single
title: "Tutorial 29: Toán học Động học Robot (Translation, Rotation, Transformation Matrix & Động học xe vi sai)"
permalink: /posts/2026/11/ros2-tutorial-29/
author_profile: true
---

[⬅ Quay lại bài: Động học, Odometry và Điều khiển Robot (ros2_control)](/posts/2026/11/dong-hoc-odometry-ros2-control/) | [⬅ Bài trước: Tutorial 28 - Tiêu chuẩn /cmd_vel & Lập trình Node Teleop](/posts/2026/11/ros2-tutorial-28/) | [Bài tiếp: Tutorial 30 - Giới thiệu ros2_control & Bộ điều khiển ➡](/posts/2026/11/ros2-tutorial-30/)

---

## 1. Mục tiêu

Trước khi viết code điều khiển bánh xe hay tính toán vị trí (**Odometry**), chúng ta cần nắm chắc **nền tảng toán học của Động học Robot (Robot Kinematics)**:
1. Biết cách quy đổi tọa độ một vật thể từ hệ quy chiếu của Robot sang hệ quy chiếu Thế giới thông qua **Véc-tơ tịnh tiến (Translation Vector)**, **Ma trận quay (Rotation Matrix)** và **Ma trận biến đổi đồng nhất (Transformation Matrix)**.
2. Xây dựng được hệ phương trình **Động học thuận (Forward Kinematics)** và **Động học nghịch (Inverse Kinematics)** cho xe tự hành 2 bánh vi sai (*Differential Drive*).
3. Thực hành tính toán Translation Vector và Rotation Matrix trực tiếp bằng Python trên ROS 2 với `turtlesim`.

---

## 2. Phép biến đổi Hệ trục Tọa độ trong không gian 2D

Trong thực tế, robot luôn làm việc với ít nhất 2 hệ quy chiếu:
* **Hệ quy chiếu Thế giới (World Frame – $$(x_W, y_W)$$):** Gắn cố định với môi trường (bản đồ phòng, nhà kho).
* **Hệ quy chiếu Robot (Robot Frame – $$(x_R, y_R)$$):** Gắn tại tâm robot và di chuyển/xoay theo thân xe.

Giả sử cảm biến trên robot (Camera/LiDAR) phát hiện một người đứng tại tọa độ $$P_R = [x_P, y_P]^T$$ so với tâm robot. Làm sao để biết chính xác người đó đang đứng ở tọa độ $$P_W = [x_P^W, y_P^W]^T$$ nào trên bản đồ Thế giới?

### 2.1. Phép Tịnh tiến (Translation Vector)

Trường hợp đơn giản nhất: Robot đã di chuyển tới vị trí $$T = \begin{bmatrix} T_x \\ T_y \end{bmatrix}$$ trong thế giới nhưng **chưa xoay** (trục $$x_R, y_R$$ vẫn song song với $$x_W, y_W$$).

![Minh họa Translation Vector](/images/tutorial29/01-translation.png)

Khi đó, tọa độ của người trong hệ quy chiếu Thế giới đơn giản là phép cộng hai véc-tơ:

$$P_W = T + P_R \iff \begin{bmatrix} x_P^W \\ y_P^W \end{bmatrix} = \begin{bmatrix} T_x \\ T_y \end{bmatrix} + \begin{bmatrix} x_P \\ y_P \end{bmatrix}$$

**Ví dụ minh họa (theo hình trên):** Robot đứng ở $$T = [3, 2]^T$$, nhìn thấy người ở vị trí $$P_R = [2, 1]^T$$ so với thân xe ⇒ Tọa độ thực của người trên bản đồ là:

$$\begin{bmatrix} x_P^W \\ y_P^W \end{bmatrix} = \begin{bmatrix} 3 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 3 \end{bmatrix}$$

---

### 2.2. Phép Quay (Rotation Matrix)

Trường hợp thứ hai: Tâm robot nằm trùng gốc tọa độ Thế giới ($$T = [0, 0]^T$$), nhưng thân xe đã **xoay ngược chiều kim đồng hồ một góc $$\theta$$** (ví dụ $$\theta = 30^\circ$$).

![Minh họa Rotation Matrix](/images/tutorial29/02-rotation.png)

Để quy đổi tọa độ điểm $$(x_P, y_P)$$ từ hệ trục xoay $$(x_R, y_R)$$ về hệ trục cố định $$(x_W, y_W)$$, ta nhân véc-tơ tọa độ với **Ma trận quay 2D (Rotation Matrix)** $$R(\theta)$$:

$$\begin{bmatrix} x_P^W \\ y_P^W \end{bmatrix} = \underbrace{\begin{bmatrix} \cos(\theta) & -\sin(\theta) \\ \sin(\theta) & \cos(\theta) \end{bmatrix}}_{R(\theta)} \begin{bmatrix} x_P \\ y_P \end{bmatrix}$$

---

### 2.3. Phép Quay kết hợp Tịnh tiến (Roto-Translation) & Ma trận Biến đổi Đồng nhất (Transformation Matrix)

Trong thực tế, robot không bao giờ chỉ tịnh tiến hoặc chỉ xoay riêng lẻ mà luôn thực hiện đồng thời cả hai — gọi là **Roto-Translation**:

![Tổng hợp Translation, Rotation và Roto-Translation](/images/tutorial29/03-roto-translation-overview.png)

Nếu viết rời rạc, ta phải vừa nhân ma trận quay vừa cộng véc-tơ tịnh tiến: $$P_W = R(\theta) P_R + T$$. Tuy nhiên, trong Robotics ta thường có hàng loạt khâu nối tiếp nhau (`map` → `odom` → `base_link` → `lidar_link`). Để gộp cả phép quay và phép tịnh tiến vào **một phép nhân ma trận duy nhất**, ta bổ sung thêm số $$1$$ vào cuối véc-tơ (tọa độ đồng nhất – *Homogeneous Coordinates*) để tạo thành **Ma trận Biến đổi Đồng nhất (Transformation Matrix)** kích thước $$3 \times 3$$ (trong 2D):

![Minh họa Transformation Matrix](/images/tutorial29/04-transformation-matrix.png)

$$\begin{bmatrix} x_P^W \\ y_P^W \\ 1 \end{bmatrix} = \underbrace{\begin{bmatrix} \cos(\theta) & -\sin(\theta) & T_x \\ \sin(\theta) & \cos(\theta) & T_y \\ 0 & 0 & 1 \end{bmatrix}}_{\text{Transformation Matrix}} \begin{bmatrix} x_P \\ y_P \\ 1 \end{bmatrix}$$

> 💡 **Lưu ý trong không gian 3D (như cây TF2 trong ROS 2):**  
> Ma trận biến đổi đồng nhất mở rộng lên kích thước $$4 \times 4$$, gồm ma trận quay 3D $$R_{3 \times 3}$$ (xoay theo 3 trục *Roll, Pitch, Yaw* hoặc biểu diễn bằng **Quaternion** $$(x, y, z, w)$$) và véc-tơ tịnh tiến $$T = [T_x, T_y, T_z]^T$$.

---

## 3. Động học Xe Tự hành 2 Bánh Vi sai (Differential Drive Kinematics)

### 3.1. Tư thế (Pose) và Vận tốc của Robot trên mặt phẳng 2D

Tại mỗi thời điểm $$t$$, trạng thái tư thế (Pose) của robot di động trong hệ Thế giới được xác định bởi véc-tơ 3 thành phần $$P = [x, y, \theta]^T$$ (vị trí $$x, y$$ và góc hướng $$\theta$$). Lấy đạo hàm theo thời gian, ta có **véc-tơ vận tốc của robot trong hệ Thế giới**:

![Tư thế P và đạo hàm vận tốc P_dot của robot](/images/tutorial29/05-pose-and-velocity.png)

$$P = \begin{bmatrix} x \\ y \\ \theta \end{bmatrix} \quad \Longrightarrow \quad \dot{P} = \begin{bmatrix} \dot{x} \\ \dot{y} \\ \dot{\theta} \end{bmatrix}$$

---

### 3.2. Quan hệ giữa Vận tốc 2 Bánh xe và Vận tốc Thân xe ($$V, W$$)

Xét mô hình xe tự hành 2 bánh độc lập (*Differential Drive*) với các thông số thiết kế cơ khí:
* $$W_r$$ (hay $$r$$): **Bán kính bánh xe** (*Wheel radius*, đơn vị $$\text{m}$$).
* $$W_s$$ (hay $$L$$): **Khoảng cách giữa tâm 2 bánh xe** (*Wheel separation*, đơn vị $$\text{m}$$).
* $$\dot{\varphi}_R, \dot{\varphi}_L$$: **Vận tốc góc** của bánh phải và bánh trái (đơn vị $$\text{rad/s}$$).
* $$V$$: **Vận tốc dài (tuyến tính)** của tâm xe dọc theo hướng mũi xe ($$\text{m/s}$$).
* $$W$$ (hay $$\omega$$): **Vận tốc góc** xoay quanh tâm xe ($$\text{rad/s}$$).

Khi bánh xe lăn không trượt, vận tốc dài tại tâm bánh phải (điểm $$A$$) và bánh trái (điểm $$B$$) lần lượt là:

$$V_A = W_r \dot{\varphi}_R \qquad \text{và} \qquad V_B = W_r \dot{\varphi}_L$$

Vì tâm khung xe $$C$$ nằm chính giữa đoạn nối hai bánh ($$\vec{r}_{C/A} + \vec{r}_{C/B} = \vec{0}$$), áp dụng công thức vận tốc vật rắn:

![Tính vận tốc tuyến tính tâm xe V từ vận tốc 2 bánh](/images/tutorial29/06-diff-drive-linear-vel.png)

$$2 V_C = V_A + V_B + W \times (r_{C/A} + r_{C/B}) \implies V = V_C = \frac{V_A + V_B}{2} = \frac{W_r}{2}\dot{\varphi}_R + \frac{W_r}{2}\dot{\varphi}_L$$

Tương tự, độ chênh lệch vận tốc giữa bánh phải và bánh trái chia cho khoảng cách hai bánh $$W_s$$ chính là vận tốc góc xoay của xe:

$$W = \frac{V_A - V_B}{W_s} = \frac{W_r}{W_s}\dot{\varphi}_R - \frac{W_r}{W_s}\dot{\varphi}_L$$

---

### 3.3. Ma trận Động học Tốc độ $$M_S$$ (Thuận & Nghịch)

Gộp hai phương trình trên lại dưới dạng ma trận, ta thu được **Ma trận chuyển đổi tốc độ $$M_S$$** cực kỳ quan trọng:

![Ma trận chuyển đổi vận tốc Ms và ma trận nghịch đảo Ms^-1](/images/tutorial29/07-diff-drive-matrix-ms.png)

* **Động học thuận tốc độ (Từ vận tốc 2 bánh $$\rightarrow$$ Vận tốc xe):**

$$\begin{bmatrix} V \\ W \end{bmatrix} = \underbrace{\begin{bmatrix} \frac{W_r}{2} & \frac{W_r}{2} \\ \frac{W_r}{W_s} & -\frac{W_r}{W_s} \end{bmatrix}}_{M_S} \begin{bmatrix} \dot{\varphi}_R \\ \dot{\varphi}_L \end{bmatrix}$$

* **Động học nghịch tốc độ (Inverse Kinematics — Từ lệnh `/cmd_vel` $$(V, W)$$ $$\rightarrow$$ Vận tốc cần cấp cho 2 động cơ):**  
  Ta chỉ cần tính ma trận nghịch đảo $$M_S^{-1}$$ (đây chính là phương trình sẽ lập trình trong node `simple_controller` ở [Tutorial 32](/posts/2026/11/ros2-tutorial-32/)):

$$\begin{bmatrix} \dot{\varphi}_R \\ \dot{\varphi}_L \end{bmatrix} = M_S^{-1} \begin{bmatrix} V \\ W \end{bmatrix} = \begin{bmatrix} \frac{1}{W_r} & \frac{W_s}{2 W_r} \\ \frac{1}{W_r} & -\frac{W_s}{2 W_r} \end{bmatrix} \begin{bmatrix} V \\ W \end{bmatrix}$$

---

### 3.4. Chuyển Vận tốc từ Hệ Robot sang Hệ Thế giới & Phương trình Động học Tổng quát

Trong hệ trục gắn trên thân xe, robot 2 bánh vi sai chỉ có thể tiến/lùi dọc trục $$x_R$$ với vận tốc $$V$$ và **không thể trượt ngang** theo trục $$y_R$$ (vận tốc ngang $$= 0$$ — gọi là ràng buộc *Non-holonomic*). Do đó véc-tơ vận tốc trong hệ Robot là $$[V, 0, W]^T$$.

Nhân véc-tơ này với ma trận quay $$R(\theta)$$ để chiếu sang hệ quy chiếu Thế giới:

![Chiếu vận tốc từ hệ trục Robot sang hệ trục Thế giới](/images/tutorial29/08-robot-to-world-vel.png)

$$\begin{bmatrix} \dot{x} \\ \dot{y} \\ \dot{\theta} \end{bmatrix} = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} V \\ 0 \\ W \end{bmatrix} = \begin{bmatrix} V \cos\theta \\ V \sin\theta \\ W \end{bmatrix}$$

Cuối cùng, thay $$V$$ và $$W$$ theo vận tốc góc hai bánh $$(\dot{\varphi}_R, \dot{\varphi}_L)$$, ta thu được **Phương trình Động học thuận hoàn chỉnh của Robot 2 bánh vi sai** (nền tảng để tính **Wheel Odometry** ở [Tutorial 33](/posts/2026/11/ros2-tutorial-33/)):

![Phương trình động học hoàn chỉnh từ tốc độ bánh xe ra vận tốc thế giới](/images/tutorial29/09-forward-kinematics-full.png)

$$\begin{bmatrix} \dot{x} \\ \dot{y} \\ \dot{\theta} \end{bmatrix} = \begin{bmatrix} \frac{W_r}{2}\cos\theta & \frac{W_r}{2}\cos\theta \\ \frac{W_r}{2}\sin\theta & \frac{W_r}{2}\sin\theta \\ \frac{W_r}{W_s} & -\frac{W_r}{W_s} \end{bmatrix} \begin{bmatrix} \dot{\varphi}_R \\ \dot{\varphi}_L \end{bmatrix}$$

---

## 4. Thực hành ROS 2: Tính Translation Vector & Rotation Matrix với `turtlesim`

Để trực quan hóa ngay hai phép biến đổi cơ bản nhất (Translation Vector và Rotation Matrix), chúng ta viết một node Python lắng nghe tọa độ của 2 chú rùa `/turtle1/pose` và `/turtle2/pose` trong `turtlesim`, sau đó tính toán phép biến đổi từ `turtle1` sang `turtle2`.

**Mã nguồn (`simple_turtlesim_kinematics.py`):**

```python
#!/usr/bin/env python3
import math
import rclpy
from rclpy.node import Node
from turtlesim.msg import Pose


class SimpleTurtlesimKinematics(Node):
    def __init__(self):
        super().__init__("simple_turtlesim_kinematics")
        self.turtle1_pose_sub_ = self.create_subscription(
            Pose, "/turtle1/pose", self.turtle1PoseCallback, 10
        )
        self.turtle2_pose_sub_ = self.create_subscription(
            Pose, "/turtle2/pose", self.turtle2PoseCallback, 10
        )

        self.last_turtle1_pose_ = Pose()
        self.last_turtle2_pose_ = Pose()

    def turtle1PoseCallback(self, pose):
        self.last_turtle1_pose_ = pose

    def turtle2PoseCallback(self, pose):
        self.last_turtle2_pose_ = pose

        # 1. Tính Translation Vector (Tx, Ty) từ turtle1 -> turtle2
        Tx = self.last_turtle2_pose_.x - self.last_turtle1_pose_.x
        Ty = self.last_turtle2_pose_.y - self.last_turtle1_pose_.y

        # 2. Tính góc xoay tương đối theta và Ma trận quay 2D R(theta)
        theta_rad = self.last_turtle2_pose_.theta - self.last_turtle1_pose_.theta
        theta_deg = 180.0 * theta_rad / math.pi

        self.get_logger().info(
            "\n"
            "Translation Vector turtle1 -> turtle2\n"
            f"  Tx: {Tx:.3f}\n"
            f"  Ty: {Ty:.3f}\n"
            "Rotation Matrix turtle1 -> turtle2\n"
            f"  theta (rad): {theta_rad:.3f} | theta (deg): {theta_deg:.2f}\n"
            f"  |R11  R12| = |{math.cos(theta_rad):+.3f}  {-math.sin(theta_rad):+.3f}|\n"
            f"  |R21  R22|   |{math.sin(theta_rad):+.3f}  { math.cos(theta_rad):+.3f}|\n"
        )


def main():
    rclpy.init()
    node = SimpleTurtlesimKinematics()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

### Chạy thử nghiệm trên Terminal:
```bash
# Terminal 1: Mở môi trường turtlesim
ros2 run turtlesim turtlesim_node

# Terminal 2: Tạo thêm chú rùa thứ 2 tại tọa độ (3.0, 4.0) góc 0.5 rad
ros2 service call /spawn turtlesim/srv/Spawn "{x: 3.0, y: 4.0, theta: 0.5, name: 'turtle2'}"

# Terminal 3: Chạy node tính Kinematics và quan sát Translation Vector + Rotation Matrix
ros2 run amr_py_examples simple_turtlesim_kinematics
```

---

[⬅ Quay lại bài: Động học, Odometry và Điều khiển Robot (ros2_control)](/posts/2026/11/dong-hoc-odometry-ros2-control/) | [⬅ Bài trước: Tutorial 28 - Tiêu chuẩn /cmd_vel & Lập trình Node Teleop](/posts/2026/11/ros2-tutorial-28/) | [Bài tiếp: Tutorial 30 - Giới thiệu ros2_control & Bộ điều khiển ➡](/posts/2026/11/ros2-tutorial-30/)
