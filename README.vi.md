# Anomaly-Driven Inquiry (ADI)

Một Cursor Agent Skill cho tư duy phản biện có cấu trúc — phát hiện điều "sai sai", đưa ra giả thuyết cạnh tranh, tìm biến ẩn, và cập nhật mental model mà không rơi vào chủ nghĩa ngược đời.

[English](./README.md)

## Vấn đề

LLM thường:

* Lặp lại quan điểm số đông khi được hỏi bình thường
* Trả lời câu hỏi khoảnh khắc ("X có giúp không?") mà bỏ qua chu kỳ (thích nghi, cân bằng nội môi, cai)
* Đưa tương quan như thể là cơ chế
* Chỉ đào sâu khi người dùng chủ động đẩy

Ví dụ thực tế ([EXAMPLES.md](./EXAMPLES.md)): hỏi về cà phê → câu trả lời quen thuộc. Cùng model AI, khi được hướng tìm bất thường và homeostasis → adenosine, cortisol, tolerance, withdrawal — một mental model phong phú hơn hẳn.

ADI mã hóa sự chuyển đổi đó thành quy trình 7 bước.

## Giải pháp

| Bước | Việc cần làm |
|------|----------------|
| 1. Baseline | Nêu consensus một cách công bằng |
| 2. Anomalies | Tìm quan sát không khớp kỳ vọng |
| 3. Competing hypotheses | 3–5 giả thuyết cho mỗi bất thường |
| 4. Hidden variables | Đổi góc nhìn (homeostasis, incentive, selection bias…) |
| 5. Perspective expansion | Time, scale, stakeholders, levels, feedback loops |
| 6. Elimination | Cố "giết" từng giả thuyết; đề xuất kiểm chứng |
| 7. Revision | Cập nhật mental model — consensus vẫn có thể đúng nhất |

**Câu hỏi cốt lõi:** *"Quan sát nào sẽ đáng ngạc nhiên nếu câu trả lời phổ biến đã là toàn bộ câu chuyện?"*

**Không phải mục tiêu:** Chứng minh consensus sai.

**Mục tiêu:** Phát hiện phần giải thích còn thiếu.

## Dành cho ai?

* **Nghiên cứu & học** — đọc tài liệu, sinh giả thuyết, gắn nhãn `[Verified]` / `[Inference]` / `[Assumption]`
* **Đọc tin / sức khỏe / productivity** — không dừng ở bài PR quen thuộc
* **Hệ thống tri thức cá nhân (PKM)** — ghi câu hỏi tốt hơn, không chỉ câu trả lời
* **Người dùng AI** — khi cần chiều sâu hơn câu trả lời "an toàn"

Bổ sung cho skill hành vi code như [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) — một cái cho *cách code*, ADI cho *cách hỏi*.

## Cài đặt

```powershell
git clone https://github.com/YOUR_USERNAME/anomaly-driven-inquiry-skill.git
Copy-Item -Recurse anomaly-driven-inquiry-skill\skills\anomaly-driven-inquiry $env:USERPROFILE\.cursor\skills\
```

Khởi động lại Cursor hoặc mở session agent mới.

Chi tiết: [CURSOR.md](./CURSOR.md)

## Cách dùng

```
Apply ADI to the claim that [X].
```

```
Consensus nói [Y]. Có bất thường nào nếu ta tin hoàn toàn vào điều đó?
```

```
Mở rộng perspective cho [can thiệp] — time, scale, stakeholders, levels, feedback loops.
```

## Nguồn gốc

Skill này ra đời từ cuộc hội thoại "So sánh trực giác AI & con người", case study caffeine. Người dùng nhận ra AI mặc định theo số đông, nhưng quy trình có cấu trúc (bất thường → giả thuyết → mẫu ẩn → kiểm chứng) dẫn tới khung homeostasis.

Walkthrough đầy đủ: [EXAMPLES.md](./EXAMPLES.md)

## License

MIT — xem [LICENSE](./LICENSE).
