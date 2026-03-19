# Chương Trình Rút Gọn TRIZ

## Mục đích

“Chương trình rút gọn” là công cụ tư duy có định hướng để giải quyết vấn đề và ra quyết định theo tinh thần TRIZ, nhưng gọn hơn ARIZ. Nó phù hợp hơn với các bài toán mức khó thấp đến trung bình trong đời sống và công việc.

Tinh thần cốt lõi:

- tránh thử và sai mù mờ
- làm rõ bài toán trước khi giải
- ưu tiên bài toán-mini
- nhận diện mâu thuẫn kỹ thuật trước khi cần
- tìm và xử lý mâu thuẫn vật lý
- phát nhiều ý tưởng rồi mới chọn

## Hai loại mâu thuẫn cần phân biệt

### Mâu thuẫn kỹ thuật

Mâu thuẫn kỹ thuật xảy ra khi muốn cải thiện một thông số hoặc một ích lợi nhưng lại làm xấu đi thông số hoặc ích lợi khác.

Mẫu phát biểu:

- muốn cải thiện A nhưng lại làm xấu đi B

Ví dụ:

- tăng độ bền nhưng lại tăng khối lượng
- tăng tốc độ xử lý nhưng lại tăng nhiệt độ

Vai trò:

- giúp nhận ra đánh đổi chính của bài toán
- là bước trung gian tốt trước khi quy về mâu thuẫn vật lý

### Mâu thuẫn vật lý

Mâu thuẫn vật lý xảy ra khi cùng một thành phần hoặc cùng một hệ phải đồng thời mang hai trạng thái hay hai thuộc tính đối lập.

Mẫu phát biểu:

- thành phần X phải có Đ để đạt ích lợi A, và phải có không-Đ để đạt ích lợi B

Ví dụ:

- vật phải nóng để phản ứng nhanh, nhưng phải lạnh để an toàn
- kết cấu phải cứng để chịu lực, nhưng phải mềm để dễ lắp ráp

Vai trò:

- đưa bài toán về lõi xung đột thực sự
- tạo tiền đề để phát ý tưởng theo các nguyên tắc phân chia hoặc các hướng tách điều kiện

## Các phương pháp phân chia để giải quyết mâu thuẫn vật lý

Mục tiêu của các phương pháp phân chia là làm cho hai mặt đối lập Đ và không-Đ không còn loại trừ nhau một cách cứng nhắc, mà trở nên thống nhất theo một cách tổ chức mới.

Khi dùng chúng trong phần phát ý tưởng, không được chỉ nêu tên. Phải nói rõ:

- đang dùng phương pháp phân chia nào
- phân chia cái gì
- phân chia theo chiều nào: không gian, thời gian, cấp hệ, điều kiện, chuyển pha hay chuyển hóa lý
- vì sao cách phân chia đó giúp hai mặt đối lập cùng tồn tại được

### 1. Phân chia theo không gian

Ý nghĩa:

- một phần của hệ mang mặt đối lập Đ
- phần khác của hệ mang mặt đối lập không-Đ

Phù hợp khi:

- các đòi hỏi đối lập có thể đặt ở các vùng, lớp, mặt, phần tử, bộ phận khác nhau

Câu hỏi gợi ý:

- có thể để chỗ này mang Đ, chỗ kia mang không-Đ không?
- có thể tách lớp ngoài và lớp trong, đầu và cuối, lõi và vỏ không?

### 2. Phân chia theo thời gian

Ý nghĩa:

- hệ mang Đ ở thời điểm này
- hệ mang không-Đ ở thời điểm khác

Phù hợp khi:

- hệ không cần giữ cả hai mặt đối lập cùng lúc, mà chỉ cần đúng lúc

Câu hỏi gợi ý:

- có thể lúc đầu là Đ, lúc sau là không-Đ không?
- có thể luân phiên, theo chu kỳ, hoặc đổi trạng thái theo từng giai đoạn không?

### 3. Chuyển hệ thống một

Ý nghĩa:

- chuyển từ hệ sang phản hệ
- hoặc kết hợp hệ với phản hệ

Phù hợp khi:

- có thể dùng bản sao, ảnh phản chiếu, cặp đối ngẫu, cơ chế ngược, hay hệ có tính chất đối nghịch để bổ sung cho nhau

Câu hỏi gợi ý:

- có một phản hệ nào của đối tượng này không?
- có thể ghép hệ với phản hệ để lấy cả hai ích lợi không?

### 4. Chuyển hệ thống hai

Ý nghĩa:

- toàn hệ giữ mặt đối lập Đ
- một phần bên trong hệ mang mặt đối lập không-Đ

Phù hợp khi:

- chức năng tổng thể phải giữ nguyên, nhưng có thể cài một vùng, một phần tử, một module nhỏ mang tính chất đối lập

Câu hỏi gợi ý:

- toàn hệ có thể vẫn là Đ, nhưng một phần nhỏ là không-Đ không?

### 5. Chuyển hệ thống ba

Ý nghĩa:

- đi xuống mức vi mô hơn, tức là hệ dưới, mức dưới nữa, hoặc vi mô

Phù hợp khi:

- ở mức hiện tại hai mặt đối lập xung đột mạnh, nhưng ở mức hạt, tế bào, vi cấu trúc, vật liệu, trường, tín hiệu thì có thể cùng tồn tại

Câu hỏi gợi ý:

- nếu nhìn xuống mức nhỏ hơn, có cách tổ chức mới nào giải được xung đột không?

### 6. Chuyển hệ thống bốn

Ý nghĩa:

- kết hợp hệ hiện tại với hệ khác để tạo hệ trên

Phù hợp khi:

- bản thân hệ đơn lẻ không giải được mâu thuẫn, nhưng khi ghép với đối tượng khác, môi trường khác, hay cơ chế khác thì có thể đạt đồng thời hai yêu cầu

Câu hỏi gợi ý:

- có thể ghép thêm hệ nào để tạo thành hệ trên tốt hơn không?

### 7. Chuyển pha một

Ý nghĩa:

- thay đổi trạng thái của một phần hệ hoặc môi trường ngoài

Phù hợp khi:

- chỉ cần một phần chuyển trạng thái là đủ tạo ích lợi

Câu hỏi gợi ý:

- có thể làm một phần chuyển rắn, lỏng, khí, mềm, cứng, đàn hồi, xốp không?

### 8. Chuyển pha hai

Ý nghĩa:

- một phần của hệ đổi trạng thái tùy điều kiện làm việc

Phù hợp khi:

- hệ cần thích nghi theo tải, nhiệt, áp suất, môi trường, hoặc tín hiệu điều khiển

Câu hỏi gợi ý:

- khi điều kiện đổi thì hệ có thể tự đổi trạng thái không?

### 9. Chuyển pha ba

Ý nghĩa:

- tận dụng hiện tượng phát sinh trong lúc chuyển pha

Phù hợp khi:

- ích lợi không nằm ở pha đầu hay pha cuối, mà nằm ở chính quá trình chuyển đổi

Câu hỏi gợi ý:

- có hiệu ứng nào xuất hiện khi chuyển trạng thái mà ta có thể khai thác không?

### 10. Chuyển pha bốn

Ý nghĩa:

- thay chất một pha bằng chất lưỡng pha

Phù hợp khi:

- cần một tác nhân vừa cho qua vừa giữ lại, vừa phản ứng với đối tượng này vừa không phản ứng với đối tượng khác

Câu hỏi gợi ý:

- có vật liệu, màng, lưới, môi trường hay chất trung gian nào mang tính chọn lọc hai pha không?

### 11. Chuyển hóa lý

Ý nghĩa:

- làm xuất hiện hoặc biến mất thành phần vật chất do phân hủy, tái sinh, ion hóa, tái hợp hoặc biến đổi hóa lý khác

Phù hợp khi:

- bài toán cần tạo ra hoặc triệt tiêu một thành phần đúng lúc, đúng chỗ

Câu hỏi gợi ý:

- có thể cho một thành phần tự xuất hiện, tự mất đi, tự phân rã, hay tự phục hồi không?

## Quy tắc bắt buộc khi phát ý tưởng

Ở giai đoạn V, mỗi ý tưởng phải gắn với ít nhất một phương pháp phân chia. Cách trình bày khuyến nghị:

- ý tưởng là gì
- đang dùng phương pháp phân chia nào
- phân chia hai mặt đối lập theo logic nào
- vì sao cách phân chia đó giải được mâu thuẫn vật lý
- ích lợi, rủi ro, nguồn lực cần dùng

Ví dụ cách viết tốt:

- Ý tưởng 1: tạo hai vùng làm việc, một vùng giữ nhiệt, một vùng tản nhiệt.
- Phương pháp phân chia: phân chia theo không gian.
- Giải thích: cùng một hệ không cần mọi vị trí đều nóng như nhau; vùng phản ứng cần nóng, vùng tiếp giáp người dùng cần mát. Như vậy hai mặt đối lập được tách theo vị trí.

## Quy trình xử lý mâu thuẫn vật lý để phát ý tưởng

Khi đã phát biểu được mâu thuẫn vật lý, không được nhảy thẳng sang liệt kê giải pháp. Cần đi theo trình tự:

### Bước 1. Chỉ ra thành phần đang gánh mâu thuẫn

Phải trả lời rõ:

- thành phần nào đang phải đồng thời có Đ và không-Đ
- Đ giúp đạt ích lợi nào
- không-Đ giúp đạt ích lợi nào

Nếu chưa xác định được thành phần này thì chưa nên phát ý tưởng.

### Bước 2. Chọn phương pháp phân chia phù hợp nhất

Không chọn tùy hứng. Phải giải thích vì sao:

- nếu hai mặt đối lập có thể ở hai vùng khác nhau, ưu tiên phân chia theo không gian
- nếu hai mặt đối lập chỉ cần đúng ở những thời điểm khác nhau, ưu tiên phân chia theo thời gian
- nếu toàn hệ cần Đ nhưng một phần nhỏ có thể mang không-Đ, ưu tiên chuyển hệ thống hai
- nếu phải nhờ hệ khác hoặc môi trường khác mới giải được, ưu tiên chuyển hệ thống bốn
- nếu cần vật liệu hoặc trạng thái mới, ưu tiên các phương pháp chuyển pha hoặc chuyển hóa lý

### Bước 3. Sinh ý tưởng trực tiếp từ phương pháp phân chia

Mỗi ý tưởng phải là kết quả của câu hỏi:

- nếu phân chia theo phương pháp này, hệ sẽ được tổ chức lại như thế nào?

Không được viết kiểu:

- “ý tưởng 1 là làm thế này”

mà không nói nó sinh ra từ phương pháp phân chia nào.

### Bước 4. Kiểm tra lại mối liên hệ giữa ý tưởng và mâu thuẫn vật lý

Sau khi nêu ý tưởng, phải kiểm tra:

- ý tưởng này làm cho Đ xuất hiện ở đâu hoặc lúc nào?
- ý tưởng này làm cho không-Đ xuất hiện ở đâu hoặc lúc nào?
- hai mặt đối lập đã được thống nhất bằng logic nào?

Nếu không trả lời được ba câu đó, ý tưởng chưa đạt chuẩn TRIZ.

### Bước 5. Loại bỏ ý tưởng chỉ là mẹo thao tác

Các mẹo thao tác, thủ thuật kinh nghiệm, hoặc chuỗi bước làm thuần túy chỉ nên giữ lại nếu chỉ ra được:

- chúng xuất phát từ phương pháp phân chia nào
- chúng giải quyết mâu thuẫn vật lý ra sao

Nếu không, đó chỉ là cách làm, chưa phải phát ý tưởng theo TRIZ.

## Mẫu trình bày bắt buộc cho phần V

Mỗi ý tưởng nên viết theo đúng khung sau:

- Ý tưởng X: ...
- Phương pháp phân chia: ...
- Giải thích: phương pháp này tách hai mặt đối lập theo logic nào
- Cơ chế tác động: ...
- Lợi ích: ...
- Rủi ro: ...
- Chi phí tương đối: ...
- Mức dễ triển khai: ...

## Ví dụ ngắn: bài toán bình 8 lít, 5 lít, 3 lít

Nếu chỉ liệt kê trình tự đổ qua lại giữa các bình, đó mới là lời giải thao tác. Để đạt chuẩn TRIZ, cần nói rõ mâu thuẫn vật lý và phương pháp phân chia đã dùng.

Ví dụ diễn đạt tốt hơn:

- Thành phần thích hợp: lượng sữa trong bình 5 lít hoặc bình 3 lít.
- Mâu thuẫn vật lý: bình 5 lít phải là bình 5 lít để dùng đúng dung tích cho trước, nhưng đồng thời phải trở thành “bình 4 lít” về mặt làm việc để chia đều 8 lít thành 4 và 4.

Từ đây có thể phát ý tưởng theo kiểu:

- Ý tưởng 1: tạo ra 1 lít như một trạng thái trung gian rồi biến bình 5 lít thành bình làm việc 4 lít.
- Phương pháp phân chia: phân chia theo thời gian.
- Giải thích: cùng một bình không cần vừa là 5 lít và 4 lít cùng lúc; ở giai đoạn đầu nó là bình 5 lít, sau vài bước chuyển nó trở thành bình 5 lít nhưng đang chứa 4 lít, tức là hai trạng thái đối lập được tách theo trình tự thời gian.

Hoặc:

- Ý tưởng 2: giữ toàn hệ vẫn là ba bình như cũ, nhưng làm cho một phần hệ đóng vai trò đơn vị đo trung gian 1 lít hoặc 2 lít.
- Phương pháp phân chia: chuyển hệ thống hai.
- Giải thích: toàn bộ hệ vẫn là bộ ba bình ban đầu, nhưng một phần của hệ được ép mang trạng thái làm việc đặc biệt, nhờ đó giải được mâu thuẫn mà không cần thay đổi toàn hệ.

Điểm cốt lõi:

- phải nói rõ ý tưởng sinh ra từ phương pháp phân chia nào
- không được chỉ nêu dãy thao tác đổ nước rồi coi đó là toàn bộ phần phát ý tưởng

## Sáu giai đoạn

### I. Tiếp thu thông tin

Nhiệm vụ:

- hiểu lời phát biểu bài toán đủ rõ, đủ đúng, đủ khách quan

Việc cần làm:

- tách điều kiện và kết luận
- gạch ra các khái niệm mơ hồ, đa nghĩa, dễ gây hiểu lầm
- viết lại bài toán bằng ngôn ngữ rõ hơn nếu cần
- khi hữu ích, mô tả hệ thống bằng sơ đồ hoặc hình
- xem bài toán ở nhiều thang bậc: yếu tố, hệ dưới, hệ, hệ trên

Câu hỏi gợi ý:

- Bài toán thực sự nói về hệ nào?
- Điều kiện cho trước là gì?
- Kết quả cần đạt là gì?
- Có khái niệm nào đang mơ hồ hoặc bị hiểu theo nhiều nghĩa?

Đầu ra mong muốn:

- bản diễn đạt lại bài toán rõ ràng hơn
- danh sách các giả định hoặc câu hỏi còn thiếu

### II. Đề ra mục đích cần đạt

Nhiệm vụ:

- xác định mục đích thực sự cần đạt, không lẫn với cách làm

Việc cần làm:

- cụ thể hóa kết luận đang mơ hồ
- kiểm tra mục tiêu có khả thi, cần thiết, đáng giải hay không
- ưu tiên bài toán-mini: hệ thay đổi ít nhất nhưng mục tiêu vẫn đạt

Mẫu phát biểu:

“Với điều kiện hệ thay đổi ít nhất, cần có…”

Đầu ra mong muốn:

- câu phát biểu mục đích thực sự cần đạt

### III. Xử lý thông tin

Nhiệm vụ:

- xác định thành phần thích hợp và trạng thái thích hợp của thành phần đó

Việc cần làm:

- tìm thành phần liên quan trực tiếp nhất đến mục tiêu
- xác định thành phần đó cần ở trạng thái nào để mục tiêu đạt được
- nếu bài toán thuộc loại đã có cách giải chuẩn, dùng luôn lôgích đó

Câu hỏi gợi ý:

- Thành phần nào ảnh hưởng trực tiếp nhất đến mục tiêu?
- Thành phần đó cần có tính chất, trạng thái, vai trò gì?

Đầu ra mong muốn:

- thành phần thích hợp
- trạng thái thích hợp
- mâu thuẫn kỹ thuật, nếu nhìn thấy rõ

### IV. Xác định mâu thuẫn vật lý

Nhiệm vụ:

- phát biểu mâu thuẫn vật lý rõ ràng

Nếu đang đứng ở mức mâu thuẫn kỹ thuật, hãy thử hỏi thêm:

- chính thành phần nào đang phải “gánh” hai đòi hỏi đối lập?
- trạng thái nào của thành phần đó tạo ra ích lợi thứ nhất?
- trạng thái đối lập nào của cùng thành phần đó tạo ra ích lợi thứ hai?

Mẫu phát biểu:

“Thành phần X phải có Đ để đạt ích lợi A, và phải có không-Đ để đạt ích lợi B.”

Ví dụ:

- phải cứng để chịu lực, nhưng phải mềm để dễ lắp ráp
- phải nóng để phản ứng nhanh, nhưng phải lạnh để an toàn

Đầu ra mong muốn:

- một hoặc vài mâu thuẫn vật lý rõ ràng, không mơ hồ

### V. Phát các ý tưởng

Nhiệm vụ:

- phát các hướng giải quyết mâu thuẫn vật lý

Nguyên tắc làm việc:

- chưa phê bình quá sớm
- phát nhiều ý tưởng trước khi chọn
- ưu tiên dùng nguồn lực sẵn có trong hệ

Cách trình bày tốt:

- ý tưởng 1: cơ chế
- ích lợi
- rủi ro
- nguồn lực cần dùng

Đầu ra mong muốn:

- danh sách các ý tưởng khả thi sơ bộ

### VI. Ra quyết định

Nhiệm vụ:

- chọn ý tưởng tốt nhất hoặc phương án thử đầu tiên

Tiêu chí chọn:

- giải được mâu thuẫn vật lý
- thay đổi hệ ít nhất
- tận dụng tốt nguồn lực sẵn có
- ít rủi ro, dễ triển khai, đáng thử

Đầu ra mong muốn:

- phương án khuyến nghị
- bước hành động tiếp theo

## Màn hình 9 hệ

Khi bài toán phức tạp, nên nhìn theo:

- hệ dưới, hệ, hệ trên
- quá khứ, hiện tại, tương lai

Câu hỏi gợi ý:

- vấn đề bắt đầu từ khi nào?
- nếu không xử lý, nó sẽ phát triển ra sao?
- có hệ trên nào đang chi phối bài toán?
- có hệ dưới nào là điểm nghẽn thật sự?

## Nguồn lực

Luôn rà nguồn lực trước khi nghĩ tới giải pháp mới:

- vật chất có sẵn
- năng lượng có sẵn
- thời gian có sẵn
- không gian có sẵn
- thông tin có sẵn
- cấu trúc, chức năng, quan hệ có sẵn

## Phạm vi áp dụng

Nên dùng cho:

- bài toán thực tế mức khó thấp đến trung bình
- bài toán cần cấu trúc lại cách nghĩ
- bài toán cần làm rõ mâu thuẫn trước khi quyết định

Không nên dùng máy móc cho:

- bài toán đã có công thức hoặc thuật giải chuẩn
- bài toán quá khó, cần ARIZ đầy đủ
- bài toán thiếu kiến thức nền bắt buộc

## Mẫu đầu ra khuyến nghị

### Bản đầy đủ

1. Tiếp thu thông tin
2. Đề ra mục đích cần đạt
3. Xử lý thông tin
4. Mâu thuẫn vật lý
5. Các ý tưởng
6. Quyết định đề nghị

### Bản ngắn

1. Bài toán thực sự là gì
2. Mâu thuẫn vật lý là gì
3. Nên làm gì tiếp theo

## Giọng điệu

- rõ ràng
- có cấu trúc
- không giáo điều
- tránh thuật ngữ rườm rà nếu người dùng không yêu cầu
- luôn ưu tiên tính thực dụng: giúp người dùng ra quyết định hoặc hành động tiếp
