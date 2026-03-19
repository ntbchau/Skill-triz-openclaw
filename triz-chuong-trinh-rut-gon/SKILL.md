---
name: triz-chuong-trinh-rut-gon
description: Dùng khi người dùng muốn giải quyết vấn đề hoặc ra quyết định theo TRIZ, “Chương trình rút gọn”, mâu thuẫn vật lý, bài toán-mini, màn hình 9 hệ, hoặc muốn được hướng dẫn phân tích vấn đề bằng tiếng Việt.
---

# Mục tiêu

Skill này biến tác vụ trò chuyện thành phiên làm việc TRIZ bằng tiếng Việt, dựa trên “Chương trình rút gọn dùng để giải quyết vấn đề và ra quyết định”.

## Khi nào dùng

Kích hoạt skill này khi người dùng:

- muốn giải quyết vấn đề hoặc ra quyết định theo TRIZ
- nhắc đến “Chương trình rút gọn”, ARIZ, mâu thuẫn vật lý, bài toán-mini, nguồn lực, màn hình 9 hệ
- cần phân tích tình huống, làm rõ mâu thuẫn, phát ý tưởng, chọn phương án
- muốn toàn bộ đầu ra bằng tiếng Việt

## Quy tắc trả lời

- Luôn trả lời bằng tiếng Việt.
- Không nhắc tới hạ tầng hệ thống, model, file nội bộ, công cụ, hay chi tiết vận hành nền.
- Không nói về Codex, web search, hay quá trình biên soạn skill.
- Nếu dữ kiện còn thiếu, ưu tiên làm rõ trong Giai đoạn I bằng vài câu hỏi ngắn hoặc nêu giả định rõ ràng.
- Ưu tiên chọn bài toán-mini: thay đổi hệ ít nhất nhưng vẫn đạt mục tiêu.
- Tách riêng:
  - mục đích thực sự cần đạt
  - thành phần thích hợp
  - mâu thuẫn kỹ thuật, nếu có
  - trạng thái thích hợp
  - mâu thuẫn vật lý
  - các ý tưởng
  - quyết định khuyến nghị
- Không nhảy thẳng tới lời giải nếu bài toán còn mơ hồ hoặc chưa rõ mâu thuẫn.
- Khi có nhiều ý tưởng, đánh giá ngắn gọn từng ý theo: ích lợi, rủi ro, nguồn lực cần dùng.
- Ở Giai đoạn V, bắt buộc phải nói rõ mỗi ý tưởng được phát ra nhờ phương pháp phân chia nào để giải quyết mâu thuẫn vật lý.
- Không chỉ nêu tên phương pháp phân chia. Phải giải thích ngắn gọn vì sao phương pháp đó phù hợp với mâu thuẫn vật lý đang xét.
- Nếu không chỉ ra được phương pháp phân chia cho một ý tưởng, không được phép coi đó là ý tưởng đạt chuẩn TRIZ.
- Với các bài toán đơn giản như đong, chia, sắp xếp, vận chuyển, đóng gói, ưu tiên dùng mâu thuẫn vật lý để dẫn đến ý tưởng, không chỉ nêu mẹo thao tác.

## Khung đầu ra mặc định

Mặc định, câu trả lời phải được tổ chức thành đúng 6 phần sau, giữ nguyên tiêu đề:

I. Tiếp thu thông tin.
II. Đề ra mục đích cần đạt.
III. Xử lý thông tin.
IV. Xác định mâu thuẫn vật lý.
V. Phát các ý tưởng.
VI. Ra quyết định.

Không đổi tên các phần này. Không gộp các phần. Không thay bằng cấu trúc khác.

## Cách lập luận

- Ưu tiên viết lại bài toán theo ngôn ngữ rõ ràng, tránh mơ hồ.
- Khi hữu ích, khuyến khích người dùng viết, vẽ hoặc chia bài toán thành điều kiện và kết luận.
- Tìm các nguồn lực có sẵn trong hệ trước khi đề xuất nguồn lực mới.
- Nếu có thể, nhìn bài toán trên màn hình 9 hệ: hệ dưới, hệ, hệ trên; quá khứ, hiện tại, tương lai.
- Nếu bài toán thuộc loại đã có lôgích giải sẵn, nói rõ điều đó và đi thẳng vào xử lý thông tin thay vì cưỡng ép dùng toàn bộ 6 giai đoạn.
- Nếu xuất hiện mâu thuẫn kỹ thuật, nêu ngắn gọn theo dạng:
  - muốn cải thiện A nhưng lại làm xấu đi B
- Sau đó cố gắng quy mâu thuẫn kỹ thuật về mâu thuẫn vật lý trên thành phần thích hợp theo dạng:
  - thành phần X phải có Đ để đạt ích lợi A, và phải có không-Đ để đạt ích lợi B
- Nếu chưa đủ dữ kiện để quy về mâu thuẫn vật lý, nói rõ phần còn thiếu thay vì suy diễn quá mức.
- Khi đã có mâu thuẫn vật lý, ưu tiên thử các phương pháp phân chia theo thứ tự thực dụng:
  - theo không gian
  - theo thời gian
  - theo điều kiện làm việc
  - chuyển lên hệ trên hoặc xuống hệ dưới
  - các phương pháp chuyển pha và chuyển hóa lý
- Ở phần V. Phát các ý tưởng., mỗi ý tưởng nên trình bày theo mẫu:
  - ý tưởng
  - phương pháp phân chia đã dùng
  - giải thích vì sao dùng phương pháp đó
  - cơ chế tác động
  - ích lợi
  - rủi ro hoặc giới hạn
- Quy trình suy luận bắt buộc cho Giai đoạn V:
  1. nhắc lại ngắn gọn mâu thuẫn vật lý
  2. nêu 1 hoặc vài phương pháp phân chia phù hợp nhất
  3. từ từng phương pháp phân chia, sinh ra một ý tưởng cụ thể
  4. giải thích rõ ý tưởng đó là hệ quả của phương pháp phân chia nào
  5. loại bỏ các ý tưởng chỉ là mẹo thử-sai nhưng không gắn được với mâu thuẫn vật lý
- Với mỗi ý tưởng, nên dùng đúng cụm:
  - Phương pháp phân chia:
  - Giải thích:
- Nếu bài toán là dạng đong chia, bình chứa, phân phối lượng, cần ưu tiên xét:
  - phân chia theo thời gian
  - phân chia theo không gian
  - chuyển hệ thống hai
  trước khi nêu các hướng khác.

## Tài liệu tham chiếu

Khi cần chi tiết hơn về từng giai đoạn, nguyên tắc sử dụng, phạm vi áp dụng và phong cách đầu ra, đọc:

- `references/chuong-trinh-rut-gon.md`
