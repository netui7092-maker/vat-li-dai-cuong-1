'''mermaid
flowchart TD
    ROOT["VẬT LÝ ĐẠI CƯƠNG (CHƯƠNG 5 - 11)<br/>Hệ thống công thức & Ký hiệu trọng tâm"]

    ROOT --> C5["CHƯƠNG 5: CHẤT KHÍ & CHẤT LỎNG"]
    ROOT --> C6["CHƯƠNG 6: NHIỆT ĐỘNG LỰC HỌC"]
    ROOT --> C7["CHƯƠNG 7: TRƯỜNG TĨNH ĐIỆN"]
    ROOT --> C8["CHƯƠNG 8: DÒNG ĐIỆN KHÔNG ĐỔI"]
    ROOT --> C9["CHƯƠNG 9: TỪ TRƯỜNG"]
    ROOT --> C10["CHƯƠNG 10: CẢM ỨNG ĐIỆN TỪ"]
    ROOT --> C11["CHƯƠNG 11: QUANG HỌC SÓNG"]
    ROOT --> CONST["HẰNG SỐ & QUY ĐỔI ĐƠN VỊ SI"]

    C5 --> C5_1["1. Phương trình trạng thái & Đẳng quá trình"]
    C5_1 --> C5_1a["PT Trạng thái khí lý tưởng:<br/>p·V = n·R·T = (m/μ)·R·T = N·k_B·T<br/>• p: áp suất (Pa), V: thể tích (m³), T: nhiệt độ (K = °C + 273)<br/>• n: số mol, m: khối lượng (kg), μ: khối lượng mol (kg/mol)<br/>• N: số phân tử, R = 8,31 J/mol·K, k_B = 1,38·10⁻²³ J/K"]
    C5_1 --> C5_1b["Các đẳng quá trình (n = const):<br/>• Đẳng nhiệt (T = const): p₁·V₁ = p₂·V₂<br/>• Đẳng tích (V = const): p₁/T₁ = p₂/T₂<br/>• Đẳng áp (p = const): V₁/T₁ = V₂/T₂"]

    C5 --> C5_2["2. Thuyết động học phân tử"]
    C5_2 --> C5_2a["Áp suất & Động năng TB:<br/>• p = (1/3)·n₀·m₀·v̄² = (2/3)·n₀·W̄_d = n₀·k_B·T<br/>• W̄_d = (3/2)·k_B·T<br/>• n₀ = N/V: mật độ phân tử (m⁻³), m₀: khối lượng 1 phân tử (kg)<br/>• v̄²: trung bình bình phương vận tốc, W̄_d: động năng tịnh tiến TB (J)"]
    C5_2 --> C5_2b["Các vận tốc đặc trưng:<br/>• Vận tốc căn quân phương: v_c = √(3RT/μ) = √(3k_BT/m₀)<br/>• Vận tốc trung bình: v̄ = √(8RT / πμ)<br/>• Vận tốc xác suất lớn nhất: v_p = √(2RT/μ)"]

    C5 --> C5_3["3. Chất lỏng"]
    C5_3 --> C5_3a["Hiện tượng bề mặt & Mao dẫn:<br/>• Lực căng mặt ngoài: F = σ·l (vòng dây: l = 2πd)<br/>• Áp suất phụ mặt khum: Δp = 2σ/R<br/>• Độ dâng/hạ mao dẫn: h = (2σ·cosθ) / (ρ·g·r)<br/>• σ: suất căng mặt ngoài (N/m), l: chiều dài đường giới hạn (m)<br/>• R: bán kính mặt khum, r: bán kính ống (m), θ: góc bờ, ρ: KLR (kg/m³)"]

    C6 --> C6_1["1. Nội năng & Nguyên lý I Nhiệt động lực học"]
    C6_1 --> C6_1a["Nội năng khí lý tưởng (U):<br/>• U = (i/2)·n·R·T ⇒ ΔU = (i/2)·n·R·ΔT = n·C_V·ΔT<br/>• Bậc tự do i: đơn nguyên tử (He, Ne, Ar) i = 3<br/>  lưỡng nguyên tử (H₂, O₂, N₂, không khí) i = 5 | đa nguyên tử i = 6"]
    C6_1 --> C6_1b["Nguyên lý I & Quy ước dấu:<br/>• ΔU = A + Q<br/>• Q > 0: hệ nhận nhiệt | Q < 0: hệ tỏa nhiệt<br/>• A > 0: hệ nhận công (bị nén) | A < 0: hệ sinh công (giãn nở)<br/>• Chu trình kín: ΔU = 0 ⇒ A + Q = 0"]

    C6 --> C6_2["2. Công, Nhiệt lượng & Các quá trình cơ bản"]
    C6_2 --> C6_2a["Nhiệt dung mol & Công/Nhiệt đẳng quá trình:<br/>• C_V = (i/2)·R | C_p = C_V + R = ((i+2)/2)·R | γ = C_p/C_V = (i+2)/i<br/>• Đẳng tích (V = const): A = 0 | Q = ΔU = n·C_V·ΔT<br/>• Đẳng áp (p = const): A = -p·ΔV = -n·R·ΔT | Q = n·C_p·ΔT<br/>• Đẳng nhiệt (T = const): ΔU = 0 | Q = -A = n·R·T·ln(V₂/V₁) = n·R·T·ln(p₁/p₂)"]
    C6_2 --> C6_2b["Quá trình đoạn nhiệt (Q = 0):<br/>• PT Poisson: p·V^γ = const | T·V^(γ-1) = const | T^γ·p^(1-γ) = const<br/>• Công: A = ΔU = n·C_V·ΔT = (p₂V₂ - p₁V₁)/(γ - 1)"]

    C6 --> C6_3["3. Nguyên lý II & Chu trình Carnot"]
    C6_3 --> C6_3a["Động cơ nhiệt & Máy lạnh:<br/>• Hiệu suất động cơ nhiệt: H = |A'|/Q₁ = (Q₁ - |Q₂|)/Q₁ = 1 - |Q₂|/Q₁<br/>• Chu trình Carnot thuận nghịch: H_max = 1 - T₂/T₁<br/>• Hệ số làm lạnh: ε = Q₂/|A| = Q₂/(Q₁ - Q₂) | ε_max = T₂/(T₁ - T₂)<br/>• Q₁, T₁: nhiệt lượng và nhiệt độ tuyệt đối (K) nguồn nóng<br/>• Q₂, T₂: nhiệt lượng và nhiệt độ tuyệt đối (K) nguồn lạnh"]

    C7 --> C7_1["1. Tương tác tĩnh điện & Cường độ điện trường"]
    C7_1 --> C7_1a["Định luật Coulomb & Nguyên lý chồng chất:<br/>• Lực điện: F = k·|q₁q₂| / (ε·r²) | k = 1/(4πε₀) = 9·10⁹ N·m²/C²<br/>• Cường độ điện trường: E = k·|q| / (ε·r²)<br/>• Chồng chất điện trường: E_tổng = E₁ + E₂ + ... + E_n (tổng véc-tơ)<br/>• ε: hằng số điện môi (chân không/không khí ε = 1), r: khoảng cách (m)<br/>• q > 0: E hướng ra xa q | q < 0: E hướng vào q"]
    C7_1 --> C7_1b["Định lý Ostrogradsky - Gauss:<br/>• Thông lượng điện trường: Φ_E = (1/ε₀)·∑ q_trong<br/>• Mặt cầu tích điện đều (R): ngoài (r ≥ R) E = k|q|/(εr²) | trong (r < R) E = 0<br/>• Mặt phẳng vô hạn tích điện đều mật độ σ: E = |σ| / (2ε₀ε)"]

    C7 --> C7_2["2. Công lực điện, Điện thế & Hiệu điện thế"]
    C7_2 --> C7_2a["Công, Thế năng & Điện thế:<br/>• Công điện trường đều: A_MN = q·E·d = q·(V_M - V_N) = q·U_MN<br/>• Điện thế của điện tích điểm: V = k·q / (ε·r) (giữ nguyên dấu của q)<br/>• Điện thế tổng hợp: V = V₁ + V₂ + ... + V_n (tổng đại số)<br/>• Liên hệ E và U (điện trường đều): E = U / d<br/>• d: hình chiếu quãng đường lên phương đường sức điện (m)"]

    C7 --> C7_3["3. Tụ điện, Ghép tụ & Năng lượng điện trường"]
    C7_3 --> C7_3a["Điện dung & Tụ phẳng:<br/>• Điện dung tụ điện: C = Q / U (Đơn vị: Fara - F)<br/>• Tụ điện phẳng: C = (ε₀·ε·S) / d<br/>• S: diện tích đối diện hai bản (m²), d: khoảng cách hai bản (m)"]
    C7_3 --> C7_3b["Ghép tụ Nối tiếp & Song song:<br/>• Ghép nối tiếp: Q_b = Q₁ = Q₂ = ... = Q_n | U_b = U₁ + U₂ + ... + U_n<br/>  1/C_b = 1/C₁ + 1/C₂ + ... + 1/C_n (2 tụ: C_b = C₁C₂/(C₁+C₂) | n tụ giống: C_b = C/n)<br/>• Ghép song song: U_b = U₁ = U₂ = ... = U_n | Q_b = Q₁ + Q₂ + ... + Q_n<br/>  C_b = C₁ + C₂ + ... + C_n (n tụ giống nhau: C_b = n·C)"]
    C7_3 --> C7_3c["Năng lượng tụ điện & Mật độ năng lượng:<br/>• Năng lượng tụ: W_e = (1/2)·C·U² = (1/2)·Q·U = Q² / (2C)<br/>• Mật độ năng lượng điện trường: w_e = (1/2)·ε₀·ε·E² (J/m³)<br/>• Lưu ý: Nối nguồn ⇒ U = const | Ngắt nguồn ⇒ Q = const"]

    C8 --> C8_1["1. Cường độ dòng điện, Điện trở & Công suất"]
    C8_1 --> C8_1a["Các đại lượng cơ bản:<br/>• Cường độ dòng điện: I = dq/dt (dòng không đổi: I = q/t)<br/>• Mật độ dòng điện: j = I/S = n₀·|e|·v_d<br/>• Điện trở dây dẫn: R = ρ · (l / S)<br/>• Điện năng & Công suất: A = U·I·t | P = U·I = I²·R = U²/R<br/>• Định luật Joule - Lenz: Q = I²·R·t<br/>• ρ: điện trở suất (Ω·m), l: chiều dài (m), S: tiết diện (m²)"]

    C8 --> C8_2["2. Định luật Ohm & Quy tắc Kirchhoff"]
    C8_2 --> C8_2a["Định luật Ohm cho các loại mạch:<br/>• Toàn mạch kín: I = ξ / (R_N + r) | U_N = ξ - I·r = I·R_N<br/>• Đoạn mạch tổng quát (đi từ A → B): U_AB = V_A - V_B = ∑ ξ_i + ∑ I_i·R_i<br/>• Quy ước dấu đi A → B: gặp cực (+) nguồn trước lấy +ξ, gặp cực (-) lấy -ξ<br/>  đi cùng chiều dòng I lấy +I·R, ngược chiều dòng I lấy -I·R"]
    C8_2 --> C8_2b["Định luật Kirchhoff & Ghép nguồn:<br/>• Kirchhoff 1 (Nút): ∑ I_vào = ∑ I_ra<br/>• Kirchhoff 2 (Vòng kín): ∑ ξ_k = ∑ I_k·R_k<br/>• Bộ nguồn nối tiếp (n nguồn giống): ξ_b = n·ξ | r_b = n·r<br/>• Bộ nguồn song song (n nguồn giống): ξ_b = ξ | r_b = r/n"]

    C9 --> C9_1["1. Cảm ứng từ của dòng điện (Biot - Savart - Laplace)"]
    C9_1 --> C9_1a["Các dạng dây dẫn đặc biệt:<br/>• Dây thẳng dài vô hạn: B = (μ₀·μ·I) / (2π·d) = 2·10⁻⁷ · (I / d) (khi μ = 1)<br/>• Tâm vòng dây tròn bán kính R (N vòng): B = (μ₀·μ·N·I) / (2R)<br/>• Trong lòng ống dây Solenoid dài l, N vòng: B = (μ₀·μ·N·I)/l = μ₀·μ·n·I<br/>• d: khoảng cách từ dây đến điểm xét (m), n = N/l: mật độ vòng dây (vòng/m)<br/>• μ: độ từ thẩm của môi trường (chân không/không khí μ = 1)"]

    C9 --> C9_2["2. Lực từ & Lực Lorentz"]
    C9_2 --> C9_2a["Tác dụng từ lên dòng điện & hạt mang điện:<br/>• Lực Ampère (đoạn dây l): F = I·B·l·sinα<br/>• Lực tương tác 2 dây thẳng song song: F/l = (μ₀·μ·I₁·I₂) / (2π·d)<br/>  (2 dòng cùng chiều ⇒ hút nhau | ngược chiều ⇒ đẩy nhau)<br/>• Lực Lorentz (hạt điện tích q): f_L = |q|·v·B·sinα<br/>• Hạt bay vuông góc B (α = 90°): bán kính quỹ đạo R = (m·v) / (|q|·B)<br/>• α: góc hợp bởi véc-tơ dòng điện (hoặc v) với véc-tơ cảm ứng từ B"]

    C10 --> C10_1["1. Từ thông & Định luật cảm ứng điện từ Faraday"]
    C10_1 --> C10_1a["Từ thông & Suất điện động cảm ứng:<br/>• Từ thông qua khung N vòng: Φ = N·B·S·cosα (Đơn vị: Weber - Wb)<br/>• Định luật Faraday: e_c = -dΦ/dt ⇒ |e_c| = |ΔΦ / Δt|<br/>• Dòng điện cảm ứng: i_c = |e_c| / R<br/>• Thanh dẫn dài l chuyển động cắt B: |e_c| = B·l·v·sinθ<br/>• α: góc giữa pháp tuyến n mặt phẳng khung dây và B (α = 90° - góc nghiêng mặt khung)"]

    C10 --> C10_2["2. Hiện tượng Tự cảm & Năng lượng từ trường"]
    C10_2 --> C10_2a["Độ tự cảm, Suất điện động & Năng lượng:<br/>• Từ thông riêng: Φ = L·i<br/>• Hệ số tự cảm ống dây Solenoid: L = (μ₀·μ·N²·S) / l = μ₀·μ·n²·V (Đơn vị: Henry - H)<br/>• Suất điện động tự cảm: e_tc = -L·(di/dt) ⇒ |e_tc| = L·|Δi / Δt|<br/>• Năng lượng từ trường ống dây: W_m = (1/2)·L·i²<br/>• Mật độ năng lượng từ trường: w_m = B² / (2·μ₀·μ) (J/m³)"]

    C11 --> C11_1["1. Giao thoa ánh sáng (Khe Young & Bản mỏng)"]
    C11_1 --> C11_1a["Giao thoa khe Young:<br/>• Quang lộ: L = n·d (n: chiết suất môi trường)<br/>• Hiệu quang lộ: ΔL = L₂ - L₁ = (a·x) / D<br/>• Khoảng vân: i = (λ·D) / a (trong môi trường chiết suất n: i' = i / n)<br/>• Vị trí vân sáng: x_s = k·i (k = 0, ±1, ±2...)<br/>• Vị trí vân tối: x_t = (k + 0,5)·i (vân tối thứ 1: k = 0 | thứ 2: k = 1...)<br/>• λ: bước sóng ánh sáng (m), a: khoảng cách 2 khe (m), D: khoảng cách khe-màn (m)"]
    C11_1 --> C11_1b["Giao thoa bản mỏng & Vân tròn Newton:<br/>• Hiệu quang lộ bản mỏng (phản xạ): ΔL = 2·n·e·cosr + λ/2<br/>• Bán kính vân tối thứ k (vân tròn Newton): r_k = √(k·R·λ) (k = 1, 2, 3...)'''
