# Individual reflection — [Điền họ tên]

## 1. Role

Backend engineer + AI integration. Phụ trách backend FastAPI, RAG pipeline, function calling và tích hợp tool tra cứu địa chỉ bằng Google Maps.

## 2. Đóng góp cụ thể

- Xây dựng và chỉnh sửa luồng backend cho VinFast Assistant: `FastAPI` server, orchestrator agent, retrieval và synthesis.
- Refactor hệ thống tool từ cách gọi rời rạc sang cấu trúc `backend/tools/` + `registry`, giúp dễ mở rộng khi có nhiều tool.
- Tích hợp tool `google_maps.search` để agent có thể tự tra cứu địa chỉ showroom, trạm sạc hoặc địa điểm liên quan khi người dùng hỏi.
- Bổ sung fallback khi RAG không retrieve được chunk: hệ thống vẫn trả lời bình thường nhưng không bịa trích dẫn Manual.
- Sửa các lỗi thực tế trong quá trình chạy như lỗi import khi chạy `python3 main.py`, lỗi parse `Authorization: Bearer`, lỗi OpenAI 401 do API key sai và lỗi SerpAPI 429 khi vượt rate limit.

## 3. SPEC mạnh/yếu

- Mạnh nhất: phần architecture và edge cases khá rõ. SPEC đã mô tả được vai trò của từng agent, luồng RAG, safety check và các tình huống như off-topic, low-context, rate limit, API error.
- Mạnh nhất nữa là tư duy augmentation thay vì automation. Điều này giúp sản phẩm an toàn hơn vì AI chỉ gợi ý, còn người dùng là người quyết định.
- Yếu nhất: phần tool/function calling trong SPEC ban đầu còn hẹp, mới tập trung vào warning light, ADAS và charging. Khi làm thực tế mới thấy nhu cầu tra cứu địa chỉ showroom/trạm sạc cũng rất quan trọng nhưng chưa được đưa vào sớm.
- Yếu thêm ở phần acceptance criteria: có nêu tính năng chính nhưng chưa mô tả rõ hành vi fallback khi external API lỗi hoặc khi tool bị rate limit.

## 4. Đóng góp khác

- Debug nhiều lỗi tích hợp giữa frontend và backend, đặc biệt là luồng nhập API key, trạng thái disabled của ô chat và cách frontend gửi header `Authorization`.
- Kiểm tra và cải thiện trải nghiệm vận hành khi backend chạy bằng `uvicorn` hoặc chạy trực tiếp bằng `python3 main.py`.
- Thêm xử lý graceful degradation cho tool địa chỉ: nếu SerpAPI bị rate limit thì agent không bị fail toàn bộ mà trả thông báo thân thiện hơn.

## 5. Điều học được

Trước khi làm dự án, mình nghĩ function calling chỉ là phần mở rộng nhỏ của chatbot. Sau khi triển khai mới thấy việc nối agent với tool thật sự làm thay đổi khả năng của hệ thống: model không chỉ trả lời từ prompt mà còn có thể lấy dữ liệu bên ngoài để hoàn thành tác vụ cụ thể.

Mình cũng hiểu rõ hơn rằng RAG không chỉ là “retrieve rồi nhét vào prompt”. Nếu retrieval không có context phù hợp mà hệ thống không có fallback tốt thì trải nghiệm sẽ rất tệ. Một sản phẩm AI tốt không chỉ cần câu trả lời đúng khi mọi thứ hoạt động, mà còn phải xử lý ổn khi thiếu context, sai API key hoặc external service bị rate limit.

## 6. Nếu làm lại

Mình sẽ thiết kế luôn abstraction cho tools ngay từ đầu thay vì thêm từng tool riêng lẻ. Nếu có `registry` và quy ước rõ cho function schema từ đầu thì việc mở rộng sau này sẽ nhanh hơn và ít phát sinh lỗi hơn.

Mình cũng sẽ kiểm tra kỹ hơn các failure path ngay từ ngày đầu: thiếu API key, query không retrieve được chunk, tool bị 429, hoặc frontend gửi header sai. Những lỗi này xuất hiện rất thực tế trong demo và tốn thời gian debug nếu không chuẩn bị sớm.

## 7. AI giúp gì / AI sai gì

- **Giúp:** AI hỗ trợ brainstorm cách tổ chức lại kiến trúc tool, gợi ý fallback khi RAG không có context, và hỗ trợ debug nhanh các lỗi phổ biến như `relative import`, `401 invalid_api_key`, `429 rate limit`.
- **Giúp:** AI cũng hữu ích trong việc chuyển từ một yêu cầu ngắn thành các thay đổi code cụ thể như thêm endpoint, thêm tool schema, nối function calling và xử lý graceful degradation.
- **Sai/mislead:** AI có xu hướng đề xuất giải pháp “đúng kỹ thuật” nhưng đôi khi chưa sát luồng thực tế của project, ví dụ có thể gợi ý thêm quá nhiều abstraction hoặc tính năng khi scope đang là hoàn thiện demo.
- **Bài học:** AI hỗ trợ rất tốt cho việc tăng tốc triển khai và debug, nhưng mình vẫn phải tự quyết định phạm vi, kiểm tra line-by-line và bám vào mục tiêu sản phẩm để tránh scope creep.
