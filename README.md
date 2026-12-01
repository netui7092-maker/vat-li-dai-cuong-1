```mermaid
flowchart TD
    ROOT["VẬT LÝ ĐẠI CƯƠNG (CHƯƠNG 5 - 11)\nHệ thống công thức & Ký hiệu trọng tâm"]

    ROOT --> C5["CHƯƠNG 5: CHẤT KHÍ & CHẤT LỎNG"]
    ROOT --> C6["CHƯƠNG 6: NHIỆT ĐỘNG LỰC HỌC"]
    ROOT --> C7["CHƯƠNG 7: TRƯỜNG TĨNH ĐIỆN"]
    ROOT --> C8["CHƯƠNG 8: DÒNG ĐIỆN KHÔNG ĐỔI"]
    ROOT --> C9["CHƯƠNG 9: TỪ TRƯỜNG"]
    ROOT --> C10["CHƯƠNG 10: CẢM ỨNG ĐIỆN TỪ"]
    ROOT --> C11["CHƯƠNG 11: QUANG HỌC SÓNG"]
    ROOT --> CONST["HẰNG SỐ & QUY ĐỔI ĐƠN VỊ SI"]

    %% CHƯƠNG 5
    C5 --> C5_1["1. Phương trình trạng thái & Đẳng quá trình"]
    C5_1 --> C5_1a["PT Trạng thái khí lý tưởng:\np·V = n·R·T = (m ÷ μ)·R·T = N·k_B·T\n• p: áp suất (Pa), V: thể tích (m³), T: nhiệt độ (K = °C + 273)\n• n: số mol, m: khối lượng (kg), μ: khối lượng mol (kg ÷ mol)\n• N: số phân tử, R = 8,31 J ÷ (mol·K), k_B = 1,38·10⁻²³ J ÷ K"]
    C5_1 --> C5_1b["Các đẳng quá trình (n = const):\n• Đẳng nhiệt (T = const): p₁·V₁ = p₂·V₂\n• Đẳng tích (V = const): p₁ ÷ T₁ = p₂ ÷ T₂\n• Đẳng áp (p = const): V₁ ÷ T₁ = V₂ ÷ T₂"]

    C5 --> C5_2["2. Thuyết động học phân tử"]
    C5_2 --> C5_2a["Áp suất & Động năng TB:\n• p = (1 ÷ 3)·n₀·m₀·v̄² = (2 ÷ 3)·n₀·W̄_d = n₀·k_B·T\n• W̄_d = (3 ÷ 2)·k_B·T\n• n₀ = N ÷ V: mật độ phân tử (m⁻³), m₀: khối lượng 1 phân tử (kg)\n• v̄²: trung bình bình phương vận tốc, W̄_d: động năng tịnh tiến TB (J)"]
    C5_2 --> C5_2b["Các vận tốc đặc trưng:\n• Vận tốc căn quân phương: v_c = √(3RT ÷ μ) = √(3k_BT ÷ m₀)\n• Vận tốc trung bình: v̄ = √(8RT ÷ πμ)\n• Vận tốc xác suất lớn nhất: v_p = √(2RT ÷ μ)"]

    C5 --> C5_3["3. Chất lỏng"]
    C5_3 --> C5_3a["Hiện tượng bề mặt & Mao dẫn:\n• Lực căng mặt ngoài: F = σ·l (vòng dây: l = 2πd)\n• Áp suất phụ mặt khum: Δp = 2σ ÷ R\n• Độ dâng hoặc hạ mao dẫn: h = (2σ·cosθ) ÷ (ρ·g·r)\n• σ: suất căng mặt ngoài (N ÷ m), l: chiều dài đường giới hạn (m)\n• R: bán kính mặt khum, r: bán kính ống (m), θ: góc bờ, ρ: KLR (kg ÷ m³)"]

    %% CHƯƠNG 6
    C6 --> C6_1["1. Nội năng & Nguyên lý I Nhiệt động lực học"]
    C6_1 --> C6_1a["Nội năng khí lý tưởng (U):\n• U = (i ÷ 2)·n·R·T ⇒ ΔU = (i ÷ 2)·n·R·ΔT = n·C_V·ΔT\n• Bậc tự do i: đơn nguyên tử (He, Ne, Ar) i = 3\n  lưỡng nguyên tử (H₂, O₂, N₂, không khí) i = 5 | đa nguyên tử i = 6"]
    C6_1 --> C6_1b["Nguyên lý I & Quy ước dấu:\n• ΔU = A + Q\n• Q > 0: hệ nhận nhiệt | Q < 0: hệ tỏa nhiệt\n• A > 0: hệ nhận công (bị nén) | A < 0: hệ sinh công (giãn nở)\n• Chu trình kín: ΔU = 0 ⇒ A + Q = 0"]

    C6 --> C6_2["2. Công, Nhiệt lượng & Các quá trình cơ bản"]
    C6_2 --> C6_2a["Nhiệt dung mol & Công, Nhiệt đẳng quá trình:\n• C_V = (i ÷ 2)·R | C_p = C_V + R = ((i+2) ÷ 2)·R | γ = C_p ÷ C_V = (i+2) ÷ i\n• Đẳng tích (V = const): A = 0 | Q = ΔU = n·C_V·ΔT\n• Đẳng áp (p = const): A = -p·ΔV = -n·R·ΔT | Q = n·C_p·ΔT\n• Đẳng nhiệt (T = const): ΔU = 0 | Q = -A = n·R·T·ln(V₂ ÷ V₁) = n·R·T·ln(p₁ ÷ p₂)"]
    C6_2 --> C6_2b["Quá trình đoạn nhiệt (Q = 0):\n• PT Poisson: p·V^γ = const | T·V^(γ-1) = const | T^γ·p^(1-γ) = const\n• Công: A = ΔU = n·C_V·ΔT = (p₂V₂ - p₁V₁) ÷ (γ - 1)"]

    C6 --> C6_3["3. Nguyên lý II & Chu trình Carnot"]
    C6_3 --> C6_3a["Động cơ nhiệt & Máy lạnh:\n• Hiệu suất động cơ nhiệt: H = |A'| ÷ Q₁ = (Q₁ - |Q₂|) ÷ Q₁ = 1 - |Q₂| ÷ Q₁\n• Chu trình Carnot thuận nghịch: H_max = 1 - T₂ ÷ T₁\n• Hệ số làm lạnh: ε = Q₂ ÷ |A| = Q₂ ÷ (Q₁ - Q₂) | ε_max = T₂ ÷ (T₁ - T₂)\n• Q₁, T₁: nhiệt lượng và nhiệt độ tuyệt đối (K) nguồn nóng\n• Q₂, T₂: nhiệt lượng và nhiệt độ tuyệt đối (K) nguồn lạnh"]

    %% CHƯƠNG 7
    C7 --> C7_1["1. Tương tác tĩnh điện & Cường độ điện trường"]
    C7_1 --> C7_1a["Định luật Coulomb & Nguyên lý chồng chất:\n• Lực điện: F = k·|q₁q₂| ÷ (ε·r²) | k = 1 ÷ (4πε₀) = 9·10⁹ N·m² ÷ C²\n• Cường độ điện trường: E = k·|q| ÷ (ε·r²)\n• Chồng chất điện trường: E_tổng = E₁ + E₂ + ... + E_n (tổng véc-tơ)\n• ε: hằng số điện môi (chân không, không khí ε = 1), r: khoảng cách (m)\n• q > 0: E hướng ra xa q | q < 0: E hướng vào q"]
    C7_1 --> C7_1b["Định lý Ostrogradsky - Gauss:\n• Thông lượng điện trường: Φ_E = (1 ÷ ε₀)·∑ q_trong\n• Mặt cầu tích điện đều (R): ngoài (r ≥ R) E = k|q| ÷ (εr²) | trong (r < R) E = 0\n• Mặt phẳng vô hạn tích điện đều mật độ σ: E = |σ| ÷ (2ε₀ε)"]

    C7 --> C7_2["2. Công lực điện, Điện thế & Hiệu điện thế"]
    C7_2 --> C7_2a["Công, Thế năng & Điện thế:\n• Công điện trường đều: A_MN = q·E·d = q·(V_M - V_N) = q·U_MN\n• Điện thế của điện tích điểm: V = k·q ÷ (ε·r) (giữ nguyên dấu của q)\n• Điện thế tổng hợp: V = V₁ + V₂ + ... + V_n (tổng đại số)\n• Liên hệ E và U (điện trường đều): E = U ÷ d\n•
