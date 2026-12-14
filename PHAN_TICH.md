Phân tích và thiết kế mục sản phẩm đã xem gần đây

1. Input và output

RecentlyViewed(limit) nhận số nguyên dương int. Tạo danh sách rỗng với giới hạn limit. Nếu limit là 0, số âm, số thực hoặc chuỗi thì báo ValueError với thông báo “Giới hạn phải là số nguyên dương”. Dùng type(limit) is int để giá trị True cũng bị từ chối vì bool là lớp con của int.

view(product) nhận mã sản phẩm dạng str. Hàm bỏ khoảng trắng hai đầu, chuyển thành chữ hoa rồi đưa mã lên đầu danh sách. Mã rỗng sau khi bỏ khoảng trắng bị bỏ qua. Nếu mã đã có, xóa lần xuất hiện cũ rồi đưa lên đầu nên không bị trùng. Khi vượt giới hạn, deque tự loại mã cũ nhất. Hàm không cần giá trị trả về.

items() không nhận tham số và trả về list các mã, mới nhất trước. Đây là bản sao nên sửa list kết quả không sửa lịch sử trong đối tượng. Khi chưa xem gì hoặc vừa clear(), trả list rỗng.

set_limit(limit) nhận số nguyên dương int và không trả dữ liệu. Giới hạn sai gây cùng ValueError như lúc khởi tạo, đồng thời giữ nguyên lịch sử cũ. Giảm giới hạn thì giữ các mã mới nhất. Tăng giới hạn thì giữ nguyên toàn bộ mã đang có để các lượt xem mới có thể lấp đầy giới hạn mới.

clear() không nhận tham số và xóa toàn bộ mã. Giới hạn hiện tại vẫn giữ nguyên, lượt xem kế tiếp bắt đầu lịch sử mới.

2. Hai đầu deque và thứ tự dữ liệu

Đầu trái là đầu mới nhất. view thêm mã bằng appendleft. Khi deque đầy, maxlen tự bỏ phần tử ở đầu phải, tức mã cũ nhất. Nếu thêm ở bên phải thì maxlen sẽ bỏ mã mới nhất ở bên trái, trái quy tắc nghiệp vụ.

3. Xử lý khi xem lại mã

Các bước của view là chuẩn hóa mã, bỏ qua nếu rỗng, tìm và xóa mã cũ nếu tồn tại, rồi appendleft mã vừa xem. remove tìm lần xuất hiện bằng nhau đầu tiên và báo ValueError nếu không tìm thấy. Ngoại lệ này được bỏ qua vì xem sản phẩm mới là tình huống bình thường.

Chạy tay giới hạn 3 với SP01, sp02, “ SP03 ”, SP04, rồi SP02.

Lượt | Mã chuẩn hóa | Trước khi xem | Sau khi xem
1 | SP01 | [] | [SP01]
2 | SP02 | [SP01] | [SP02, SP01]
3 | SP03 | [SP02, SP01] | [SP03, SP02, SP01]
4 | SP04 | [SP03, SP02, SP01] | [SP04, SP03, SP02]
5 | SP02 | [SP04, SP03, SP02] | [SP02, SP04, SP03]

4. Thay đổi giới hạn

deque.maxlen cố định sau khi tạo nên set_limit tạo deque mới với maxlen mới. Chép các phần tử từ trái sang phải, lấy tối đa limit mã đầu tiên. Khi giảm, phần bên phải gồm mã cũ nhất bị bỏ. Khi tăng, slice vẫn chứa toàn bộ lịch sử cũ. Xác thực giá trị mới trước khi gán giúp lịch sử không đổi nếu giới hạn sai.

5. Bộ dữ liệu kiểm chứng

Bộ dữ liệu | Thao tác | Kết quả mong đợi tính tay | Kết quả chạy thật
1 | Giới hạn 3, xem A, B, C, D | [D, C, B] | [D, C, B]
2 | Giới hạn 3, xem A, B, C, A | [A, C, B] | [A, C, B]
3 | Giới hạn 3, xem “sp01”, “ SP01 ”, “   ”, “” | [SP01] | [SP01]
4 | Giới hạn 1, xem A rồi B | [B] | [B]
5 | Giới hạn 4 xem A, B, C, D; giảm 2; tăng 3; xem E, F | [F, E, D] | [F, E, D]
6 | Giới hạn sai 0, -1, 2.5, “3” khi tạo và khi đổi | ValueError; lịch sử không đổi | ValueError; lịch sử không đổi
7 | Xóa lịch sử ở giới hạn 2, sau đó xem B | [B] | [B]
8 | 200.000 lượt theo SP0–SP49, giới hạn 20 | [SP49, SP48] ở đầu, kết thúc dưới 2 giây | pytest: [SP49, SP48], dưới 2 giây

6. Độ phức tạp và lựa chọn deque

Tìm mã đã có trong deque cần tối đa N phép so sánh, nên phần tìm và xóa trong view là O(N). appendleft là O(1). Toàn bộ view là O(N) theo giới hạn N. Nhiều lượt xem trong test chỉ có 50 mã khác nhau và deque giới hạn 20, vì thế mỗi lần dò xét tối đa 20 mã thay vì tăng theo tổng số 200.000 lượt. Thời gian đo trong môi trường chạy test là giới hạn dưới 2 giây.

items tạo list sao chép N phần tử nên thời gian O(N), bộ nhớ trả về O(N). set_limit tạo deque mới và sao chép tối đa N phần tử nên O(N) thời gian và O(N) bộ nhớ tạm trong lúc thay deque. clear xóa N phần tử, O(N). Bản thân deque giữ O(N) bộ nhớ lịch sử.

List với insert(0, mã) phải dịch chuyển các phần tử hiện có mỗi lần thêm, tốn O(N) cho riêng thao tác thêm. Kết hợp với tìm mã và xóa thì vẫn O(N), nhưng deque có appendleft O(1) và popleft O(1), phù hợp hơn cho hai đầu. Tìm mã trùng vẫn cần O(N) vì deque không có tra cứu trực tiếp theo mã. N ở mục này nhỏ, mặc định 20, nên phép tìm tuyến tính có chi phí giới hạn và chấp nhận được.
