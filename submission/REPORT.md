# Báo cáo Lab 21: Vector Feature Memory

Họ tên: **Ngô Hồng Hoàng** · MSSV: **2A202604093** · mã học viên: `hv2A202604093`.

Máy: AMD Ryzen 5 5500U, 6 lõi vật lý / 12 luồng, RAM 16.469.520.384 byte (~15,34 GiB); Windows 11 Home Single Language, Python 3.13.17. Dùng `compose.yaml`, mỗi engine 4 CPU logic và 3 GiB RAM; Docker VM có khoảng 7,43 GiB RAM. Các container ngoài lab được dừng khi đo. `PGHOSTADDR=127.0.0.1` tránh chờ IPv6; các phép đo bổ sung dùng `OPENBLAS_NUM_THREADS=1`, `OMP_NUM_THREADS=1` để hạn chế tranh CPU ở client. Tệp frozen không thay đổi.

CP0: Cohere agreement@10 = 1,0; PaySim và tập con sinh lại khớp checksum. Các con số dưới đây lấy từ CSV/JSON trong `results/`; ngân sách A1 và phương án triển khai là giả định thiết kế, không phải số đo production. Các lượt có `errors>0` vẫn giữ nguyên trong dữ liệu nhưng không dùng để chứng minh đạt SLO.

**Điều kiện client:** A–C và sweep trước 20:21 ICT dùng Windows. Từ churn 20:21, phép đo bổ sung VectorChord dùng client `python:3.13-slim` (Python 3.13.18), cùng máy và thư viện pin; ban đầu qua host.docker.internal:55433. Sau một lần ngắt kết nối nữa, build lại rồi dùng TCP forward cục bộ của client `127.0.0.1:55433` → `172.19.0.3:5432` qua Docker bridge, không sửa engine, compose, RACE hay SQL. Lượt race hoàn chỉnh dùng đường mạng nội bộ này, client ghim CPU 8–11; PG vẫn 0–3, Qdrant 4–7, giới hạn RAM database không đổi. Thời gian đo bao gồm forward; không có Docker CLI trong client nên lấy mẫu CPU/RAM là null, không suy ra bằng 0. Có tiến trình dự án khác trên Windows ở giai đoạn D; chưa loại trừ hết nhiễu host. Không so ngang QPS giữa các điều kiện client/đường mạng. Mọi timestamp là ICT.

## Phần A: ngân sách SLO

**A1.** Đề xuất ngân sách 100 ms: mạng/gateway 15; xác thực và lấy feature 15; rule engine 10; tra vector 25; model và quyết định 15; ghi log/commit 10; dự phòng 10 ms. Đây là cách phân bổ giả định, cần tracing để kiểm chứng. p99 hạn chế tác động lên nhóm giao dịch chậm nhất; trung bình thấp có thể che đuôi dài. Không cộng p99 của từng bước rồi coi là p99 toàn luồng, vì còn phụ thuộc tương quan và hàng đợi.

**A2.** `results/fraud.csv`, `index=none`: bộ nhớ 70.119 dòng × 10 chiều, 9.526 truy vấn; p50 **16.75 ms**, p99 **54.048 ms**, recall **1.0**, catch@1% **0.8915**. Exact đã vượt ngân sách p99 trên máy này nên chưa đáp ứng yêu cầu hiện tại. Xấp xỉ tuyến tính từ p99 cho ngưỡng 25 ms là 70.119×25/54.048 ≈ 32434 dòng. Đây chỉ là phép ngoại suy: cache, parallelism và network khiến quan hệ thực tế không hoàn toàn tuyến tính. Ở 100 triệu dòng, dự báo thô p99 khoảng 77.1 s và riêng 10 số float32 đã khoảng 4 GB, chưa kể overhead.

**A3.** `results/ramp.csv`, `pg-hnsw`, `ef_search=40`; [biểu đồ ramp](../results/ramp.png):

| client | QPS | p99 ms | L=X×R |
|---:|---:|---:|---:|
| 1 | 248.8 | 5.82 | 1.0 |
| 2 | 515.0 | 5.51 | 2.0 |
| 4 | 977.6 | 6.26 | 4.0 |
| 8 | 1428.2 | 11.62 | 8.0 |
| 16 | 1406.9 | 26.53 | 16.01 |
| 32 | 1368.8 | 65.63 | 32.04 |
| 64 | 1143.2 | 298.67 | 64.77 |

Đầu gối khoảng 8 client: tăng lên 16 không tăng throughput, p99 vượt 25 ms. Little dùng độ trễ **trung bình**, ví dụ 1.428,2×5,60/1.000 ≈ 8 và 1.406,9×11,38/1.000 ≈ 16,01. Với 2.000 TPS, cận dưới là ceil(2.000/1.428,2) = **2 replica tương đương**; chia tải đều khoảng 1.000 TPS/replica. Chưa bao gồm dự phòng N+1, biến động và ảnh hưởng replication; cần đo lại cả luồng.

## Phần B: index và đánh đổi

**B1.** Điểm có núm search nhỏ nhất đạt recall ≥0,90 **và không lỗi**, khi các núm search khác ở mặc định (`results/sweep.csv`; build hiện tại lưu thêm trong `state.json`). Các thử nghiệm epsilon bổ sung thuộc Phần D. [Đường cong Pareto](../results/pareto.png) do công cụ gốc vẽ gộp cả điểm lỗi, 1/8 client và hai loại client: nhãn c=8 trên hình không áp dụng cho mọi điểm. Phải đối chiếu CSV và chỉ so throughput sau khi lọc lỗi, cùng concurrency/runtime; không lấy đường nối làm so sánh công bằng mọi điểm.

| engine | opt | build s | dung lượng MB | RAM MB | set | recall | client | QPS | p99 ms |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| pg-hnsw | mặc định | 89.5 | 371.1 | 891.4 | ef_search=20 | 0.9069 | 8 | 1475.2 | 13.5 |
| pg-vchordrq | mặc định | 20.0 | 394.4 | 905.3 | probes=10 | 0.9051 | 8 | 792.5 | 25.97 |
| qd-int8 | mặc định | 13.1 | 755.0 | 822.9 | ef=64 | 0.9523 | 1 | 243.1 | 5.43 |
| pg-halfvec | mặc định | 102.2 | 185.6 | 991.7 | ef_search=40 | 0.9523 | 8 | 1403.1 | 12.48 |
| pg-vchordrq | lists=1000,build_threads=4 | 27.1 | 416.6 | 883.0 | probes=20 | 0.9197 | 8 | 1031.9 | 18.44 |

Postgres ghi dung lượng **index**, Qdrant ghi **toàn collection trên đĩa**, không coi hai cột này là cùng loại chi phí. RAM gồm cache/container và được lấy ở thời điểm build, không phải peak hay phép đo độc lập từng index. Qdrant `build_s=13,1` là chờ optimizer sau `load_s=24,8`, tổng khoảng 37,9 s. VectorChord build nhanh hơn HNSW float32 89,5/20 ≈ **4,48 lần**, nhưng phải chọn probes và chấp nhận đánh đổi recall–CPU; index ở lượt này không nhỏ hơn HNSW. Halfvec giảm index (371,1−185,6)/371,1 ≈ **49,99%**, còn bảng vector gốc vẫn 380,8 MB. Băng thông/cache và SIMD có thể giúp search; không suy ra mọi workload đều nhanh hơn, và các điểm trong bảng chưa cùng recall.

**B2.** Ba lần cuối `pg-halfvec`, `ef_search=40`, 8 client: QPS **1424.5, 1461.2, 1368.9**; recall **0.9523, 0.9523, 0.9523**; p99 **12.23, 10.84, 13.08 ms**. Khoảng max−min/mean là **6.51%**, recall không đổi. Chênh vài phần trăm chưa đủ thuyết phục; dùng khoảng 10% làm ngưỡng sàng lọc tạm, rồi đo xen kẽ nhiều lượt và khoảng tin cậy. Đây không phải một kiểm định thống kê chỉ với ba mẫu. Các lượt Qdrant 8 client và một số lượt cũ có lỗi client khởi động sau cửa sổ đo, nên không dùng để khẳng định engine nhanh/chậm.

**B3.** `results/fraud.csv`; HNSW build lặp 3 lần/cấu hình, khoảng min–max; IVFFlat `lists=265` đo một lần. `catch` là catch ở FPR 1%, không phải accuracy hay recall vector.

| index/build | search | n | recall | fill | catch@1% | AUC | p99 ms |
|---|---|---:|---|---|---|---|---|
| none | exact | 1 | 1.0000 | 1.000 | 0.8915 | 0.9796 | 54.05 |
| hnsw m=16 | ef_search=5 | 3 | 0.4648–0.4873 | 0.500–0.501 | 0.8690–0.8880 | 0.9585–0.9682 | 3.19–7.45 |
| hnsw m=16 | ef_search=10 | 3 | 0.9138–0.9697 | 1.000 | 0.8657–0.8869 | 0.9720–0.9792 | 3.04–8.35 |
| hnsw m=16 | ef_search=20 | 3 | 0.9186–0.9733 | 1.000 | 0.8712–0.8891 | 0.9735–0.9794 | 3.10–4.99 |
| hnsw m=16 | ef_search=40 | 3 | 0.9245–0.9771 | 1.000 | 0.8749–0.8915 | 0.9752–0.9795 | 3.15–3.62 |
| hnsw m=16 | ef_search=100 | 3 | 0.9331–0.9820 | 1.000 | 0.8840–0.8915 | 0.9784–0.9795 | 3.56–5.18 |
| hnsw m=4 | ef_search=5 | 3 | 0.4056–0.4631 | 0.500–0.500 | 0.8467–0.8688 | 0.9405–0.9653 | 3.18–3.62 |
| hnsw m=4 | ef_search=10 | 3 | 0.6957–0.8680 | 1.000 | 0.8641–0.8694 | 0.9618–0.9760 | 3.16–3.57 |
| hnsw m=4 | ef_search=20 | 3 | 0.7124–0.8806 | 1.000 | 0.8694–0.8796 | 0.9694–0.9773 | 3.11–4.47 |
| hnsw m=4 | ef_search=40 | 3 | 0.7274–0.8902 | 1.000 | 0.8712–0.8840 | 0.9720–0.9779 | 3.01–4.05 |
| ivfflat | probes=1 | 1 | 0.8820 | 1.000 | 0.8939 | 0.9772 | 3.45 |
| ivfflat | probes=2 | 1 | 0.9808 | 1.000 | 0.8933 | 0.9789 | 3.39 |
| ivfflat | probes=4 | 1 | 0.9988 | 1.000 | 0.8915 | 0.9795 | 4.90 |
| ivfflat | probes=8 | 1 | 0.9999 | 1.000 | 0.8915 | 0.9796 | 4.62 |
| ivfflat | probes=32 | 1 | 1.0000 | 1.000 | 0.8915 | 0.9796 | 7.62 |

- **B3a:** ef_search=5 < k=10 giới hạn số ứng viên nên fill khoảng 0,5, không phát exception. Cần giám sát số kết quả/k, phần trăm truy vấn thiếu k và phân rã theo chi nhánh; chỉ đếm lỗi HTTP/SQL không phát hiện được.
- **B3b:** m=16/ef=5 mất gần một nửa recall nhưng catch còn 0,8690–0,8880; m=4/ef=10 có recall cao hơn (0,6957–0,8680) nhưng catch chỉ 0,8641–0,8694. Mất hàng xóm gần/nhãn quyết định không tương đương mất hàng xóm ít trọng số. Điểm fraud dùng 1/(d+0,001), dữ liệu có cụm gian lận; recall không mô tả nhãn và trọng số của hàng bị mất. Các khoảng giữa lần build có giao nhau, không khẳng định mọi chênh lệch nhỏ có ý nghĩa. Nên có cả SLO recall để kiểm kỹ thuật và catch@FPR để kiểm nghiệp vụ, thêm fill và drift.
- **B3c:** Exact ở lượt A2 chưa đạt 25 ms; ANN mua giảm độ trễ/chi phí nhưng có thể bỏ sót hàng xóm. Ở 100 triệu giao dịch, ngoại suy A2 cho thấy cần index, partition và kiểm tra quy mô thực; không chỉ nhân số replica từ 100K.
- **B3d:** `data/paysim/paysim-stats.json` cho fraud_rate_by_week tăng từ 0,00225 ở tuần 0 lên 0,02815 ở tuần 4. Đây là tỷ lệ ở nhóm TRANSFER/CASH_OUT; không phải mức tăng đã đo của catch. Bộ nhớ cũ có thể thiếu mẫu gian lận mới. Cần theo dõi drift/catch có nhãn trễ, cập nhật feature và cửa sổ dữ liệu; insert lag ≤2 s chỉ chứng minh dữ liệu mới đã tra được, không chứng minh mô hình hết drift.

## Phần C: lọc theo chi nhánh và RLS

`results/branch.csv`: mỗi ô = **fill / recall / p99 ms**, 300 truy vấn, k=10, ef=40, 1 client. Chi nhánh 1 ~9,78%; 18 ~1,04%; 95 ~0,20%.

| mode | chi nhánh 1 | chi nhánh 18 | chi nhánh 95 | foreign_rows (1/18/95) |
|---|---|---|---|---|
| post-filter | 0.388 / 0.3743 / 3.67 | 0.046 / 0.0457 / 3.54 | 1.0 / 1.0 / 4.65 | 0 / 0 / 0 |
| iterative-strict | 1.0 / 0.9203 / 3.86 | 1.0 / 0.9037 / 13.33 | 1.0 / 1.0 / 3.71 | 0 / 0 / 0 |
| iterative-relaxed | 1.0 / 0.9243 / 4.06 | 1.0 / 0.9373 / 9.29 | 1.0 / 1.0 / 4.47 | 0 / 0 / 0 |
| exact-btree | 1.0 / 1.0 / 18.07 | 1.0 / 1.0 / 5.65 | 1.0 / 1.0 / 3.83 | 0 / 0 / 0 |
| rls | 0.388 / 0.3743 / 13.01 | 0.046 / 0.0457 / 15.68 | 1.0 / 1.0 / 15.53 | 0 / 0 / 0 |
| rls-iterative | 1.0 / 0.9203 / 12.82 | 1.0 / 0.9037 / 24.18 | 1.0 / 1.0 / 13.47 | 0 / 0 / 0 |
| qdrant | 1.0 / 1.0 / 10.22 | 1.0 / 1.0 / 7.15 | 1.0 / 1.0 / 6.21 | 0 / 0 / 0 |


**C1–C2.** Nếu HNSW quét 40 ứng viên và chi nhánh phân bố đều, số hàng kỳ vọng là 40×share, fill ≈min(1,40×share/10): lần lượt 0,3912; 0,0416; 0,008. Hai nhánh lớn đo 0,388 và 0,046 khá gần ước lượng. Nhánh nhỏ nhất đo 1,0 vì planner dùng **btree bitmap + sort**, không dùng HNSW; giả định tính tay không còn đúng. Nhánh 1% thường trả rỗng hoặc ít kết quả, dù foreign_rows=0: kiểm thử không rò dữ liệu chưa bảo đảm tính hữu dụng. Luật định tuyến đề xuất: ít dòng khớp thì btree + exact, nhiều dòng thì ANN có iterative scan; chọn ngưỡng bằng số dòng và p99 đã đo. Exact-btree ở nhánh 10% p99 18,066 ms ở 1 client, chưa chứng minh chịu được tải cao. Post-filter/RLS của hai nhánh lớn đi HNSW; mọi mode PG ở nhánh nhỏ nhất đi btree.

**C3.** Ở nhánh 18, strict recall 0,9037/p99 13,333 ms; relaxed 0,9373/9,292 ms trong lượt này. Relaxed cho phép thứ tự tạm lệch để mở rộng ứng viên, cần CTE MATERIALIZED rồi ORDER BY khoảng cách ở ngoài. Quên sắp lại có thể chọn/hiển thị top-k sai thứ tự. Đây là một lượt đo; chưa suy ra chênh lệch dưới 2× luôn ổn định. Cả hai trả đủ k, còn RLS có thêm chi phí role/transaction trong công cụ.

**C4.** `results/leak-20261207-173347.json`; cả 8 phép thử đúng **kỳ vọng**, gồm các đường cố ý không an toàn:

| phép thử | visible | foreign | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

Bốn biện pháp và CI tương ứng: (1) dùng transaction + SET LOCAL cho pool; trên cùng connection chạy request B rồi request A thiếu context, assert 0 dòng, rồi đặt A và assert chỉ A; (2) view `security_invoker=true`, chạy dưới analyst và assert không foreign; (3) hàm SECURITY INVOKER, grant tối thiểu, test top-k dưới analyst và assert không foreign **lẫn đủ fill mong đợi**; (4) tách ETL có BYPASSRLS, không cho role ứng dụng là superuser/BYPASSRLS hoặc thành viên role đặc quyền, CI kiểm pg_roles/pg_auth_members và truy vấn chéo chi nhánh bằng đúng tài khoản dịch vụ. FORCE RLS không khống chế superuser/BYPASSRLS.

**C5.** Qdrant nhánh 1 dùng filtered HNSW dù recall đo bằng 1,0; điều đó không biến thuật toán thành exact. Hai nhánh còn lại có 1.864 và 358 điểm, dưới ngưỡng khoảng 2.560 vector (100 KiB/40 byte), nên payload-index exact scan. Cơ chế giống quy tắc C2. Đề xuất một service gateway lấy branch từ danh tính đã xác thực, tự chèn filter, không nhận branch do client tự khai, và chặn client truy cập Qdrant trực tiếp. CI thử bỏ/giả mạo branch; cái giá là thêm service, audit và kiểm soát quyền admin; Qdrant không tự cung cấp RLS tương đương Postgres.

## Phần D: cuộc đua giờ cao điểm

Đã dùng **2/3** lượt race, cùng mã học viên; **1** lượt sinh được leaderboard. Lượt đầu halfvec/ef=30 bị ngắt do kết nối server đóng bất ngờ; sổ `race-attempts.csv` được giữ nguyên và dữ liệu đã build lại, không xóa lượt lỗi. Chọn `pg-vchordrq`, opt `lists=1000,build_threads=4`, set `probes=40,epsilon=0.6`. Dòng `results/leaderboard.csv` tại `2026-12-07 20:38:53` khớp `submission/race-config.json`; chi tiết `results/race-hv2A202604093-pg-vchordrq-20261207-203853.json`.

QPS **2258.6**, p99 **18.24 ms**, recall trên tập sống **0.9101**, ghost **0**, lỗi **0**. Insert lag p99 **0.102 s**, erasure lag p99 **0.084 s**, write_ratio **0.996**; slo_met **True**, score **2258.6**. Sáu kiểm tra: recall=đạt, p99=đạt, no_errors=đạt, no_ghosts=đạt, fresh=đạt, writes_kept_up=đạt.

Năm lý do, dựa trên bằng chứng:

1. Ramp A cho thấy điểm bão hòa quanh 8 client, nên không chọn chỉ theo single-client p99; kiểm lại đúng tải race 16 client.
2. B đo halfvec giảm index gần một nửa nhưng churn halfvec có insert lag 21,3 s và p99 45,92 ms; tiết kiệm bộ nhớ không đủ chứng minh phù hợp ghi đồng thời. VectorChord lists=1000/probes=20 ở lượt Windows có insert lag 0,195 s nhưng vẫn trượt p99, do đó cần điều chỉnh search và kiểm trên tập sống.
3. Ba lượt lặp B2 không lỗi cho biết mức dao động; không coi cấu hình sát ngưỡng là chắc chắn tái lập trên máy giảng viên. Sweep epsilon=0,6/probes=40 trước build lại đạt recall 0,9121; sau build lại và đổi đường mạng là 0,9105. Giảm epsilon=0,5/probes=20 chỉ đạt 0,8583 nên bị loại. Race 16 client trên tập sống là kiểm tra mới, không suy ra đạt từ sweep.
4. C chứng minh có đủ kết quả và không rò dữ liệu là hai điều khác nhau; lượt race Cohere không có filter không thay thế được các kiểm thử cô lập chi nhánh.
5. Qdrant churn ghi kịp và 0 ghost nhưng p99 33,46 ms/lỗi 16 vẫn trượt; do đó kiểm cả 6 điều kiện, không chọn chỉ dựa QPS, recall hay write_ratio. Chi tiết `results/churn-qd-int8-20261207-173630.json`.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất:** thử nghiệm trong Postgres hiện có, dùng `pg-vchordrq` cho proxy sau khi đánh giá đủ SLO; chưa coi kết quả này là phê duyệt production. Race: recall 0.9101, 2258.6 QPS, p99 18.24 ms. PaySim HNSW m=16/ef=40 có catch 0,8749–0,8915; chưa đo catch của cấu hình Cohere trên giao dịch nên không chuyển con số giữa hai bài toán. Nhánh 1%: RLS-iterative fill 1,0, recall 0,9037, p99 24,185 ms ở 1 client; cần kiểm tải riêng.

**Cô lập:** role ứng dụng NOBYPASSRLS, RLS + SET LOCAL, view/hàm INVOKER; áp dụng bốn CI ở C4, audit role đặc quyền. Còn rủi ro tài khoản admin, filter sai ở service và pool cấu hình sai. Dùng Qdrant riêng sẽ thêm gateway phân quyền, backup, giám sát và quy trình xóa đồng bộ.

**Dữ liệu/xóa:** theo phạm vi `docs/LEGAL_NOTES.md`, NĐ 356 Điều 4 khoản 1 điểm k và khoản 2 nêu dữ liệu giao dịch nhạy cảm và kiểm soát truy cập; embedding chưa được chứng minh khử nhận dạng thì bảo vệ như dữ liệu gốc. Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3,5 đặt quyền xóa, ngoại lệ và xóa an toàn. Xóa mọi vector theo lineage `customer_id`, ghi nhận tombstone, lan truyền tới replica/cache; erasure lag đo 0.084 s là thời gian kỹ thuật, khác hạn xử lý hồ sơ theo NĐ 356 Điều 5 khoản 4 (phản hồi 2 ngày làm việc, thực hiện 20 ngày; trường hợp bên thứ ba 30 ngày/gia hạn theo điều kiện). Zero ghost không chứng minh byte đã mất khỏi WAL/backup/đĩa; VACUUM/optimizer chỉ thu hồi logic/vật lý theo cơ chế storage. Cần retention, kiểm soát khôi phục, áp tombstone khi restore và biện pháp xóa an toàn. Ngoại lệ theo Điều 14 khoản 2/Điều 19 phải được pháp chế xác nhận; nếu được giữ, đề xuất cách ly hồ sơ/vector ngoài serving, quyền riêng và thời hạn được duyệt, không mặc định được tiếp tục dùng chấm điểm.

**Vận hành/rollback:** với giả định dịch vụ 24/7 không chấp nhận ngừng ngoài kế hoạch, thiết kế theo tiêu chí cấp 3 của TT09 Điều 5 khoản 4 điểm c; nếu đạt ngưỡng khách hàng tại khoản 5 điểm b thì phải đánh giá cấp 4, toàn hệ thống lấy cấp cao nhất. Đây là giả định thiết kế cần tổ chức phê duyệt. Đề xuất phân loại giao dịch và vector liên kết định danh là thông tin cá nhân/hạn chế tiếp cận, áp bảo vệ và mã hóa khi lưu theo Điều 4/8. Theo các Điều 22/26/28 được tóm tắt trong đề: backup tự động, bản sao ngoài nơi chính, diễn tập restore; log tập trung chống sửa bởi chính admin; tài khoản dịch vụ có chủ trách nhiệm, đặc quyền tối thiểu. Rollback: giữ index/model/feature phiên bản cũ trên replica, canary theo catch@FPR, chuyển routing và đối soát watermark/tombstone; thời gian chuyển chưa đo, không cam kết RTO từ build_s. Điều 41 yêu cầu phương án khôi phục. Không coi TT09 nguyên bản là toàn bộ quy định hiện hành: Điều 25 đã bị bãi bỏ theo TT50/2024; trước production phải rà soát văn bản sửa đổi.

**Giới hạn:** PaySim mô phỏng; Cohere là proxy khác chiều/metric; 100K nằm trong RAM; closed loop có coordinated omission, không mô phỏng đúng mọi burst; load generator chung máy và Windows có khởi động trễ. Số đo không chứng minh an toàn pháp lý, khả năng chịu tải thực, catch của halfvec hay thứ hạng khi giảng viên replay. Phần pháp lý là phân tích tình huống theo ghi chú đề, không phải tư vấn pháp lý.

Nguồn: [LEGAL_NOTES](../docs/LEGAL_NOTES.md), [Luật 91 – cổng Chính phủ](https://chinhphu.vn/?pageid=27160&docid=214590), [NĐ 356](https://chinhphu.vn/?pageid=27160&docid=216387), [TT09 bản gốc](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532), [TT50/2024 bản ký](https://datafiles.chinhphu.vn/cpp/files/vbpq/2024/11/50-nhnn.pdf). Không khẳng định đã rà soát mọi sửa đổi sau bản gốc.

## Ghi chú dùng AI

OpenAI Codex hỗ trợ cài môi trường, tải/kiểm checksum dữ liệu, chạy công cụ gốc, gỡ lỗi kết nối IPv6, tổng hợp CSV/JSON, soạn bản báo cáo và hướng dẫn nộp theo yêu cầu học viên. Số đo do `lab.py` sinh, không sửa tay; đã kiểm checksum frozen và chạy `labkit`. Bản báo cáo do AI hỗ trợ soạn, không mặc định học viên đã tự xác nhận mọi lập luận; học viên cần đọc, đối chiếu từng bảng với `results/` và chịu trách nhiệm nội dung trước khi nộp. Không dùng số liệu tham chiếu của giảng viên.
