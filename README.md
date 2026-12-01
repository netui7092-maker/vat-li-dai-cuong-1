Bạn có thể sao chép toàn bộ đoạn mã dưới đây vào các trình hỗ trợ Mermaid (như Mermaid Live Editor, Notion, Obsidian, GitHub) để hiển thị sơ đồ dạng cây trực quan.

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
    C5_1 --> C5_1a["<b>PT Trạng thái khí lý tưởng:</b><br/>p·V = n·R·T = (m/μ)·R·T = N·k_B·T<br/><i>• p: áp suất (Pa), V: thể tích (m³)<br/>• n: số mol, m: khối lượng (g/kg), μ: khối lượng mol<br/>• R = 8,31 J/mol·K; k_B = 1,38×10⁻²³ J/K<br/>• T(K) = t(°C) + 273; N: số phân tử</i>"]
    C5_1 --> C5_1b["<b>Các đẳng quá trình (n = const):</b><br/>• Đẳng nhiệt (T = const): p₁·V₁ = p₂·V₂<br/>• Đẳng tích (V = const): p₁/T₁ = p₂/T₂<br/>• Đẳng áp (p = const): V₁/T₁ = V₂/T₂"]

    C5 --> C5_2["<b>2. Thuyết động học phân tử</b>"]
    C5_2 --> C5_2a["<b>Áp suất & Động năng TB:</b><br/>• p = (1/3)·n₀·m₀·v̄² = (2/3)·n₀·W̄_d = n₀·k_B·T<br/>• W̄_d = (3/2)·k_B·T<br/>• v_rms = √(3RT/μ) = √(3k_B·T/m₀)<br/><i>• n₀: mật độ phân tử (m⁻³), m₀: khối lượng 1 phân tử<br/>• W̄_d: động năng tịnh tiến TB, v_rms: vận tốc căn quân phương</i>"]

    C5 --> C5_3["<b>3. Chất lỏng</b>"]
    C5_3 --> C5_3a["<b>Hiện tượng bề mặt & Mao dẫn:</b><br/>• Lực căng mặt ngoài: F = σ·l (vòng dây: l = 2πd)<br/>• Áp suất phụ mặt khum: Δp = σ·(1/R₁ + 1/R₂)<br/>  (mặt cầu: Δp = 2σ/R)<br/>• Độ cao mao dẫn: h = (2σ·cosθ)/(ρ·g·r)<br/><i>• σ: hệ số căng mặt ngoài (N/m), l: chiều dài đường giới hạn<br/>• R₁, R₂, R: bán kính cong; r: bán kính ống mao dẫn<br/>• θ: góc dính ướt, ρ: khối lượng riêng chất lỏng</i>"]

    %% ==================== CHƯƠNG 6 ====================
    C6 --> C6_1["<b>1. Bậc tự do & Nội năng</b>"]
    C6_1 --> C6_1a["<b>Bậc tự do (i) & Nhiệt dung mol:</b><br/>• Đơn nguyên tử (He, Ne): i = 3<br/>• Lưỡng nguyên tử (O₂, N₂): i = 5<br/>• Đa nguyên tử (CO₂, H₂O): i = 6<br/>• C_V = (i/2)·R; C_p = C_V + R = ((i+2)/2)·R<br/>• Hệ số Poisson: γ = C_p / C_V = (i + 2)/i"]
    C6_1 --> C6_1b["<b>Nội năng (U):</b><br/>• U = (i/2)·n·R·T<br/>• ΔU = (i/2)·n·R·ΔT = n·C_V·ΔT<br/><i>• C_V, C_p: nhiệt dung mol đẳng tích, đẳng áp</i>"]

    C6 --> C6_2["<b>2. Nguyên lý I Nhiệt động lực học</b>"]
    C6_2 --> C6_2a["<b>Biểu thức & Quy ước dấu:</b><br/>ΔU = A + Q<br/>• Q > 0: hệ nhận nhiệt | Q < 0: hệ tỏa nhiệt<br/>• A > 0: hệ nhận công (nén) | A < 0: hệ sinh công (giãn)"]
    C6_2 --> C6_2b["<b>Áp dụng cho các quá trình:</b><br/>• Đẳng tích (V=const): A = 0 ⇒ ΔU = Q = n·C_V·ΔT<br/>• Đẳng áp (p=const): A = -p·ΔV = -n·R·ΔT; Q = n·C_p·ΔT<br/>• Đẳng nhiệt (T=const): ΔU = 0 ⇒ Q = -A = n·R·T·ln(V₂/V₁)<br/>• Đoạn nhiệt (Q=0): p·V^γ = const; T·V^(γ-1) = const<br/>  ΔU = A = (p₂V₂ - p₁V₁)/(γ - 1)"]

    C6 --> C6_3["<b>3. Nguyên lý II & Chu trình Carnot</b>"]
    C6_3 --> C6_3a["<b>Động cơ nhiệt & Máy lạnh:</b><br/>• Hiệu suất động cơ: H = |A|/Q₁ = 1 - |Q₂|/Q₁ ≤ 1 - T₂/T₁<br/>• Hệ số làm lạnh: ε = Q₂/|A| = Q₂/(Q₁ - Q₂) ≤ T₂/(T₁ - T₂)<br/><i>• Q₁, T₁: nhiệt lượng & nhiệt độ nguồn nóng (K)<br/>• Q₂, T₂: nhiệt lượng & nhiệt độ nguồn lạnh (K)</i>"]

    %% ==================== CHƯƠNG 7 ====================
    C7 --> C7_1["<b>1. Lực Coulomb & Điện trường</b>"]
    C7_1 --> C7_1a["<b>Tương tác tĩnh điện:</b><br/>• Lực Coulomb: F = k·|q₁·q₂| / (ε·r²)<br/>• Cường độ điện trường: E = F/|q| = k·|Q| / (ε·r²)<br/>• Chồng chất điện trường: E⃗ = E⃗₁ + E⃗₂ + ...<br/><i>• k = 1/(4πε₀) = 9×10⁹ N·m²/C²; ε: hằng số điện môi<br/>• r: khoảng cách (m); q, Q: điện tích (C)</i>"]

    C7 --> C7_2["<b>2. Điện thông & Định lý Gauss</b>"]
    C7_2 --> C7_2a["<b>Định lý O-G & Các vật đối xứng:</b><br/>• Φ_e = ∮ E⃗·dS⃗ = (∑q_trong) / (ε₀·ε)<br/>• Mặt cầu đều (r ≥ R): E = k·|Q|/(ε·r²) (trong r < R: E = 0)<br/>• Dây thẳng dài vô hạn (mật độ λ): E = |λ| / (2π·ε₀·ε·r)<br/>• Mặt phẳng vô hạn (mật độ σ): E = |σ| / (2·ε₀·ε)<br/>• Giữa 2 bản tụ phẳng: E = σ / (ε₀·ε)"]

    C7 --> C7_3["<b>3. Công lực điện & Điện thế</b>"]
    C7_3 --> C7_3a["<b>Thế năng, Điện thế (V) & Hiệu điện thế (U):</b><br/>• Công lực điện: A_MN = q·(V_M - V_N) = q·U_MN = q·E·d<br/>• Điện thế điểm (giữ nguyên dấu q): V = k·q/(ε·r); V_tổng = ∑V_i<br/>• Liên hệ E và V: E⃗ = -grad(V) (điện trường đều: E = U/d)"]

    C7 --> C7_4["<b>4. Tụ điện, Ghép tụ & Năng lượng</b>"]
    C7_4 --> C7_4a["<b>Điện dung & Năng lượng:</b><br/>• C = Q / U (tụ phẳng: C = ε₀·ε·S / d)<br/>• Năng lượng tụ: W = (1/2)·Q·U = (1/2)·C·U² = Q²/(2C)<br/>• Mật độ NL điện trường: w_e = (1/2)·ε₀·ε·E²<br/><i>• S: diện tích bản tụ (m²), d: khoảng cách 2 bản (m)</i>"]
    C7_4 --> C7_4b["<b>Ghép tụ NỐI TIẾP:</b><br/>• Q_b = Q₁ = Q₂ = ... = Q_n<br/>• U_b = U₁ + U₂ + ... + U_n<br/>• 1/C_b = 1/C₁ + 1/C₂ + ... + 1/C_n<br/>• Đặc biệt: 2 tụ ⇒ C_b = (C₁·C₂)/(C₁+C₂); n tụ giống nhau ⇒ C_b = C/n"]
    C7_4 --> C7_4c["<b>Ghép tụ SONG SONG:</b><br/>• U_b = U₁ = U₂ = ... = U_n<br/>• Q_b = Q₁ + Q₂ + ... + Q_n<br/>• C_b = C₁ + C₂ + ... + C_n<br/>• Đặc biệt: n tụ giống nhau ⇒ C_b = n·C"]

    %% ==================== CHƯƠNG 8 ====================
    C8 --> C8_1["<b>1. Cường độ dòng điện & Điện trở</b>"]
    C8_1 --> C8_1a["<b>Đại lượng cơ bản:</b><br/>• I = dq/dt; Định luật Ohm vi phân: j⃗ = σ·E⃗ = E⃗/ρ<br/>• Điện trở dây dẫn: R = ρ·(l/S)<br/>• Phụ thuộc nhiệt độ: R_t = R₀·[1 + α·(t - t₀)]<br/><i>• j: mật độ dòng (A/m²), ρ: điện trở suất (Ω·m), α: hệ số nhiệt</i>"]

    C8 --> C8_2["<b>2. Định luật Ohm & Ghép nguồn</b>"]
    C8_2 --> C8_2a["<b>Đoạn mạch chứa nguồn (đi từ A → B):</b><br/>U_AB = V_A - V_B = ∑ξ_i + ∑I_i·R_i<br/><i>• Gặp cực (+) nguồn trước → +ξ; cực (-) trước → -ξ<br/>• Đi cùng chiều I → +I·R; ngược chiều I → -I·R</i>"]
    C8 --> C8_2b["<b>Toàn mạch kín & Bộ nguồn giống nhau (ξ, r):</b><br/>• I = ξ_b / (R_N + r_b); U_N = ξ_b - I·r_b<br/>• Ghép n nguồn nối tiếp: ξ_b = n·ξ; r_b = n·r<br/>• Ghép n nguồn song song: ξ_b = ξ; r_b = r/n"]

    C8 --> C8_3["<b>3. Quy tắc Kirchhoff & Công suất</b>"]
    C8_3 --> C8_3a["<b>Kirchhoff 1 & 2:</b><br/>• Nút mạng: ∑I_vào = ∑I_ra<br/>• Vòng kín: ∑ξ_i = ∑I_k·R_k (qua nguồn -→+ lấy +ξ; cùng I lấy +IR)"]
    C8_3 --> C8_3b["<b>Công, Nhiệt lượng & Công suất:</b><br/>• Nhiệt Joule-Lenz: Q = I²·R·t<br/>• Công suất tỏa nhiệt: P = U·I = I²·R = U²/R<br/>• Công suất nguồn: P_ng = ξ·I; Hiệu suất: H = U_N/ξ = R_N/(R_N + r)<br/>• P_ngoài max = ξ²/(4r) khi R_N = r"]

    %% ==================== CHƯƠNG 9 ====================
    C9 --> C9_1["<b>1. Cảm ứng từ (B⃗) các dòng đặc biệt</b>"]
    C9_1 --> C9_1a["<b>Độ lớn cảm ứng từ (μ₀ = 4π×10⁻⁷ T·m/A):</b><br/>• Dây thẳng dài vô hạn: B = (μ₀·μ·I)/(2π·d) = 2×10⁻⁷·(μ·I/d)<br/>• Tâm vòng dây tròn (N vòng, bán kính R): B = N·(μ₀·μ·I)/(2R)<br/>• Trong ống dây Solenoid (N vòng, dài l): B = μ₀·μ·(N/l)·I = μ₀·μ·n·I<br/>• Định luật Ampere: ∮ B⃗·dl⃗ = μ₀·μ·∑I_xuyên qua<br/><i>• μ: độ từ thẩm, d: khoảng cách tới dây (m), n = N/l: mật độ vòng</i>"]

    C9 --> C9_2["<b>2. Lực từ & Tương tác dòng điện</b>"]
    C9_2 --> C9_2a["<b>Lực Ampere & Momen từ:</b><br/>• Lực Ampere lên đoạn dây l: F = I·B·l·sinα (bàn tay trái)<br/>• Lực giữa 2 dây thẳng song song: F = (μ₀·μ·I₁·I₂·l)/(2π·d)<br/>  (Cùng chiều → Hút nhau; Ngược chiều → Đẩy nhau)<br/>• Momen lực từ lên khung dây: M = N·I·B·S·sinθ (p_m = N·I·S)"]

    C9 --> C9_3["<b>3. Lực Lorentz</b>"]
    C9_3 --> C9_3a["<b>Hạt điện tích q chuyển động vận tốc v⃗:</b><br/>• Độ lớn: f_L = |q|·v·B·sinα (α là góc giữa v⃗ và B⃗)<br/>• Chuyển động tròn đều khi v⃗ ⊥ B⃗ (α = 90°):<br/>  Bán kính quỹ đạo: R = (m·v)/(|q|·B); Chu kỳ: T = (2π·m)/(|q|·B)"]

    %% ==================== CHƯƠNG 10 ====================
    C10 --> C10_1["<b>1. Từ thông & Cảm ứng điện từ</b>"]
    C10_1 --> C10_1a["<b>Từ thông & Định luật Faraday - Lenz:</b><br/>• Từ thông: Φ = N·B·S·cosα (đơn vị: Weber - Wb)<br/>  <i>(α là góc hợp bởi pháp tuyến n⃗ và B⃗)</i><br/>• Suất điện động cảm ứng: e_c = -dΦ/dt ⇒ |e_c| = |ΔΦ/Δt|<br/>• Dòng cảm ứng: i_c = |e_c|/R<br/>• Thanh dẫn dài l chuyển động vận tốc v: |e_c| = B·l·v·sinα<br/>• Định luật Lenz: Φ tăng ⇒ B⃗_c ↑↓ B⃗; Φ giảm ⇒ B⃗_c ↑↑ B⃗"]

    C10 --> C10_2["<b>2. Tự cảm & Năng lượng từ trường</b>"]
    C10_2 --> C10_2a["<b>Độ tự cảm (L) & Năng lượng:</b><br/>• Hệ số tự cảm ống dây: L = μ₀·μ·(N²/l)·S = μ₀·μ·n²·V (Henry - H)<br/>• Từ thông riêng: Φ = L·i<br/>• Suất điện động tự cảm: e_tc = -L·(di/dt) ⇒ |e_tc| = L·|Δi/Δt|<br/>• Năng lượng từ trường ống dây: W_m = (1/2)·L·i²<br/>• Mật độ NL từ trường: w_m = B² / (2·μ₀·μ)"]

    %% ==================== CHƯƠNG 11 ====================
    C11 --> C11_1["<b>1. Đại cương & Giao thoa khe Young</b>"]
    C11_1 --> C11_1a["<b>Bước sóng & Quang lộ:</b><br/>• Trong môi trường chiết suất n: λ = λ₀ / n (tần số f không đổi)<br/>• Quang lộ: L = n·d"]
    C11_1 --> C11_1b["<b>Giao thoa khe Young (a: khoảng cách 2 khe, D: khe tới màn):</b><br/>• Hiệu quang lộ: ΔL = d₂ - d₁ = (a·x)/D<br/>• Khoảng vân: i = (λ·D)/a (trong môi trường n: i' = i/n)<br/>• Vị trí vân sáng: x_s = k·i (k = 0, ±1, ±2...)<br/>• Vị trí vân tối: x_t = (k + 1/2)·i (vân tối thứ m: x = (m - 0,5)·i)<br/>• Số vân trên trường giao thoa L đối xứng:<br/>  N_s = 2·[L/(2i)] + 1; N_t = 2·[L/(2i) + 0,5]<br/>• Độ dịch hệ vân khi đặt bản mỏng dày e, chiết suất n:<br/>  Δx = ((n - 1)·e·D)/a = ((n - 1)·e/λ)·i"]

    C11 --> C11_2["<b>2. Giao thoa bản mỏng & Vân tròn Newton</b>"]
    C11_2 --> C11_2a["<b>Bản mỏng & Vân Newton (bán kính cong R):</b><br/>• Hiệu quang lộ bản mỏng dày e, góc tới i:<br/>  ΔL = 2e·√(n² - sin²i) ± λ₀/2<br/>  (Cực đại: ΔL = k·λ₀; Cực tiểu: ΔL = (2k+1)·λ₀/2)<br/>• Bán kính vân tối Newton thứ k: r_k = √(k·R·λ₀) (k = 0, 1, 2...)<br/>• Bán kính vân sáng Newton thứ k: r_k = √((k - 1/2)·R·λ₀) (k = 1, 2...)"]

    C11 --> C11_3["<b>3. Nhiễu xạ ánh sáng</b>"]
    C11_3 --> C11_3a["<b>Qua 1 khe hẹp (rộng b) & Cách tử (chu kỳ d = a + b):</b><br/>• Cực tiểu nhiễu xạ 1 khe: b·sinφ = k·λ (k = ±1, ±2...)<br/>  (Cực đại giữa nằm giữa 2 cực tiểu bậc ±1: sinφ₁ = λ/b)<br/>• Cực đại chính cách tử: d·sinφ = k·λ (k = 0, ±1, ±2...; |k| ≤ d/λ)<br/><i>• φ: góc nhiễu xạ, k: bậc cực tiểu / cực đại</i>"]

    %% ==================== HẰNG SỐ & QUY ĐỔI ====================
    CONST --> CONST_1["<b>Hằng số chuẩn & Đổi đơn vị SI:</b><br/>• e = -1,6×10⁻¹⁹ C; m_e = 9,1×10⁻³¹ kg; m_p = 1,67×10⁻²⁷ kg; c = 3×10⁸ m/s<br/>• ε₀ = 8,86×10⁻¹² C²/N·m²; μ₀ = 4π×10⁻⁷ T·m/A<br/>• 1 atm = 1,013×10⁵ Pa; 1 mmHg = 133,3 Pa; 1 lít = 10⁻³ m³<br/>• 1 cm² = 10⁻⁴ m²; 1 mm² = 10⁻⁶ m²; 1 μm = 10⁻⁶ m; 1 nm = 10⁻⁹ m<br/>• 1 μC = 10⁻⁶ C; 1 nC = 10⁻⁹ C; 1 pF = 10⁻¹² F; 1 mH = 10⁻³ H"]
