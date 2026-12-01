```mermaid
flowchart TD
    ROOT["<b>VẬT LÝ ĐẠI CƯƠNG (CHƯƠNG 5 – 11)</b><br/>Hệ thống công thức & Ký hiệu trọng tâm"]

    ROOT --> C5["<b>CHƯƠNG 5: CHẤT KHÍ & CHẤT LỎNG</b>"]
    ROOT --> C6["<b>CHƯƠNG 6: NHIỆT ĐỘNG LỰC HỌC</b>"]
    ROOT --> C7["<b>CHƯƠNG 7: TRƯỜNG TĨNH ĐIỆN</b>"]
    ROOT --> C8["<b>CHƯƠNG 8: DÒNG ĐIỆN KHÔNG ĐỔI</b>"]
    ROOT --> C9["<b>CHƯƠNG 9: TỪ TRƯỜNG</b>"]
    ROOT --> C10["<b>CHƯƠNG 10: CẢM ỨNG ĐIỆN TỪ</b>"]
    ROOT --> C11["<b>CHƯƠNG 11: QUANG HỌC SÓNG</b>"]
    ROOT --> CONST["<b>HẰNG SỐ & QUY ĐỔI ĐƠN VỊ SI</b>"]

    %% ==================== CHƯƠNG 5 ====================
    C5 --> C5_1["<b>1. Phương trình trạng thái & Đẳng quá trình</b>"]
    C5_1 --> C5_1a["<b>PT Trạng thái khí lý tưởng:</b><br/>p·V = n·R·T = (m/μ)·R·T = N·k_B·T<br/><i>• p: áp suất (Pa), V: thể tích (m³), T: nhiệt độ (K = °C + 273)<br/>• n: số mol, m: khối lượng (kg), μ: khối lượng mol (kg/mol)<br/>• N: số phân tử, R = 8,31 J/mol·K, k_B = 1,38·10⁻²³ J/K</i>"]
    C5_1 --> C5_1b["<b>Các đẳng quá trình (n = const):</b><br/>• Đẳng nhiệt (T = const): p₁·V₁ = p₂·V₂<br/>• Đẳng tích (V = const): p₁/T₁ = p₂/T₂<br/>• Đẳng áp (p = const): V₁/T₁ = V₂/T₂"]

    C5 --> C5_2["<b>2. Thuyết động học phân tử</b>"]
    C5_2 --> C5_2a["<b>Áp suất & Động năng TB:</b><br/>• p = (1/3)·n₀·m₀·v̄² = (2/3)·n₀·W̄_d = n₀·k_B·T<br/>• W̄_d = (3/2)·k_B·T<br/><i>• n₀ = N/V: mật độ phân tử (m⁻³), m₀: khối lượng 1 phân tử (kg)<br/>• v̄²: trung bình bình phương vận tốc, W̄_d: động năng tịnh tiến TB (J)</i>"]
    C5_2 --> C5_2b["<b>Các vận tốc đặc trưng:</b><br/>• Vận tốc căn quân phương: v_c = √(3RT/μ) = √(3k_BT/m₀)<br/>• Vận tốc trung bình: v̄ = √(8RT / πμ)<br/>• Vận tốc xác suất lớn nhất: v_p = √(2RT/μ)"]

    C5 --> C5_3["<b>3. Chất lỏng</b>"]
    C5_3 --> C5_3a["<b>Hiện tượng bề mặt & Mao dẫn:</b><br/>• Lực căng mặt ngoài: F = σ·l (vòng dây: l = 2πd)<br/>• Áp suất phụ mặt khum: Δp = 2σ/R<br/>• Độ dâng/hạ mao dẫn: h = (2σ·cosθ) / (ρ·g·r)<br/><i>• σ: suất căng mặt ngoài (N/m), l: chiều dài đường giới hạn (m)<br/>• R: bán kính mặt khum, r: bán kính ống (m), θ: góc bờ, ρ: KLR (kg/m³)</i>"]

    %% ==================== CHƯƠNG 6 ====================
    C6 --> C6_1["<b>1. Nội năng & Nguyên lý I Nhiệt động lực học</b>"]
    C6_1 --> C6_1a["<b>Nội năng khí lý tưởng (U):</b><br/>• U = (i/2)·n·R·T  ⇒  ΔU = (i/2)·n·R·ΔT = n·C_V·ΔT<br/><i>• Bậc tự do i: đơn nguyên tử (He, Ne, Ar) i = 3;<br/>  lưỡng nguyên tử (H₂, O₂, N₂, không khí) i = 5; đa nguyên tử i = 6</i>"]
    C6_1 --> C6_1b["<b>Nguyên lý I & Quy ước dấu:</b><br/>• ΔU = A + Q<br/><i>• Q > 0: hệ nhận nhiệt | Q < 0: hệ tỏa nhiệt<br/>• A > 0: hệ nhận công (bị nén) | A < 0: hệ sinh công (giãn nở)<br/>• Chu trình kín: ΔU = 0 ⇒ A + Q = 0</i>"]

    C6 --> C6_2["<b>2. Công,
