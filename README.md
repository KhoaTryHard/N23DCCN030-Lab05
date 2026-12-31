# Bài thực hành 05 – Two-Phase Commit (2PC) Simulator

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 05 – Transaction Management, Concurrency Control, Recovery, and Fault Tolerance**

Giáo trình: Tanenbaum & van Steen (2nd Edition), Chapter 1 (Sec 1.3.2) & Chapter 8 (Sec 8.1–8.6).

Nguồn đề: slide 53–54 của bài giảng và dòng Lecture 05 trong bảng Group 2 - Midterm Exam Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Two-Phase Commit (2PC) Simulator |
| Language / Stack | Python, Java, or Go (Sockets + WAL) |
| Architecture & Core Technical Task | 1 Coordinator + 3 Participant socket servers with synchronous Write-Ahead Logging (WAL) and abort/reboot recovery. |
| Key Deliverables | Coordinator & participant code, WAL log files, failure injection trace, design report. |
| Grading Rubric | • 2PC Protocol & State Machines (40%): Correct VOTE_REQUEST, GLOBAL_COMMIT, and GLOBAL_ABORT state transitions.<br>• Stable Storage Write-Ahead Logging (30%): Synchronous append of state transitions to local WAL files before sending.<br>• Failure Injection & Log Recovery Test (20%): Simulates participant VOTE_ABORT and crash/reboot WAL recovery.<br>• Design Report & Documentation (10%): Well-structured documentation explaining blocking limits and recovery. |

Nội dung trên slide:

> **Slide 53 – Practical Programming Lab: 2PC Simulator**
>
> ```text
> // 2PC Coordinator Pseudocode
> def execute_2pc_transaction(tx_id, participants):
>     log.append(f'START_2PC {tx_id}')
>     votes = multicast('VOTE_REQUEST', participants)
>     if all(v == 'VOTE_COMMIT' for v in votes.values()):
>         log.append(f'GLOBAL_COMMIT {tx_id}')
>         multicast('GLOBAL_COMMIT', participants)
>     else:
>         log.append(f'GLOBAL_ABORT {tx_id}')
>         multicast('GLOBAL_ABORT', participants)
> ```
>
> **Key Implementation Details**
> - Language: Python, Java, or Go.
> - Architecture: 1 Coordinator socket server + 3 Participant socket servers.
> - Stable Storage: Synchronously append state changes to local WAL log files.
> - Failure Injection: Simulate a Participant voting ABORT and reboot log recovery.

> **Slide 54 – Lab Expected Execution Trace & Evaluation Rubric**
>
> **Sample Terminal Trace Output**
> ```text
> [COORD] Tx 101 Started -> Log START_2PC
> [COORD] Multicast VOTE_REQUEST
> [P1] Log VOTE_COMMIT -> Reply VOTE_COMMIT
> [P2] Log VOTE_COMMIT -> Reply VOTE_COMMIT
> [P3] Lock Conflict! -> Log VOTE_ABORT -> Reply VOTE_ABORT
> [COORD] Recv VOTE_ABORT -> Log GLOBAL_ABORT
> [COORD] Multicast GLOBAL_ABORT
> [P1] Recv GLOBAL_ABORT -> Rollback -> Reply ACK
> [SYSTEM] Tx 101 Aborted Cleanly.
> ```
>
> **Key Implementation Details**
> - 2PC Protocol & State Machines: 40%
> - Stable Storage Write-Ahead Logging: 30%
> - Failure Injection & Log Recovery Test: 20%
> - Design Report & Documentation: 10%

### Yêu cầu bằng tiếng Việt

Viết chương trình mô phỏng giao thức cam kết hai pha với một coordinator và ba participant, mỗi bên là một server socket.

1. Cài đặt đúng các bước VOTE_REQUEST, GLOBAL_COMMIT và GLOBAL_ABORT.
2. Mỗi lần đổi trạng thái phải ghi đồng bộ vào tệp WAL cục bộ trước khi gửi thông điệp.
3. Tạo tình huống một participant bỏ phiếu ABORT.
4. Tạo tình huống tiến trình dừng, khởi động lại và phục hồi từ WAL.

Sản phẩm cần nộp gồm mã coordinator và participant, các tệp WAL, trace khi có lỗi và báo cáo thiết kế. Báo cáo cần giải thích giới hạn blocking và cách phục hồi.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Một coordinator, ba participant qua socket | [nodes.py](twopc/nodes.py), [protocol.py](twopc/protocol.py) |
| Máy trạng thái 2PC | [state.py](twopc/state.py), [ảnh commit](screenshots/commit.png) |
| Ghi WAL đồng bộ trước khi gửi | [wal.py](twopc/wal.py), [các tệp WAL](evidence) |
| Participant bỏ phiếu ABORT | [ảnh abort](screenshots/abort.png), [trace](evidence/vote-abort/trace.txt) |
| Participant dừng, phục hồi từ WAL | [ảnh P1 phục hồi](screenshots/participant-recovery.png), [WAL của P1](evidence/participant-ready-crash/data/P1/wal.jsonl) |
| Coordinator dừng, blocking và phục hồi | [ảnh COORD phục hồi](screenshots/recovery.png), [trace](evidence/coordinator-wait-crash/trace.txt) |
| Báo cáo thiết kế | [BaoCao_Lab05_N23DCCN030.pdf](report/BaoCao_Lab05_N23DCCN030.pdf) |

## 3. Cách thực hiện

```text
Client ──► COORD [WAL] ◄── TCP ──► P1 [WAL]
                       ◄── TCP ──► P2 [WAL]
                       ◄── TCP ──► P3 [WAL]
```

- **Pha 1:** coordinator ghi `START_2PC` rồi gửi `VOTE_REQUEST`. Participant ghi phiếu vào WAL, gọi `fsync`, sau đó mới trả lời. Bên đồng ý chuyển sang READY và giữ khóa.
- **Pha 2:** coordinator ghi `GLOBAL_COMMIT` khi đủ ba phiếu đồng ý. Nếu có phiếu từ chối hoặc hết hạn, coordinator ghi `GLOBAL_ABORT`. Quyết định chỉ được gửi đi sau khi đã nằm trên đĩa.
- **Phục hồi:** tiến trình khởi động lại đọc WAL để biết đang ở bước nào. Participant ở READY hỏi lại coordinator. Coordinator chưa có quyết định thì hủy giao dịch.
- **Blocking:** participant ở READY không được tự quyết định. Khi coordinator dừng, nó giữ khóa và chờ.

[Báo cáo thiết kế](report/BaoCao_Lab05_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12, không cần cài thêm thư viện. Mở PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m twopc demo
```

Lệnh chạy bốn tình huống: commit, abort, participant dừng và coordinator dừng. Mỗi tình huống tự mở bốn tiến trình và đóng lại khi xong. Để chạy đủ mười tình huống, thêm `--scenario all`. Log và WAL của mỗi lần chạy nằm trong thư mục `runs/`.

## 5. Kết quả thực hiện

Các ảnh lấy từ cùng một lần chạy `--scenario all`.

**Commit.** Cả ba participant đồng ý và lưu x lần lượt là 10, 20, 30.

![Ba phiếu đồng ý và GLOBAL_COMMIT](screenshots/commit.png)

**Abort.** P3 bị xung đột khóa nên từ chối. Cả ba giữ x = 0.

![P3 bỏ phiếu VOTE_ABORT](screenshots/abort.png)

**Participant dừng.** P1 ghi `VOTE_COMMIT` rồi dừng trước khi gửi phiếu. Coordinator hết hạn chờ và ghi `GLOBAL_ABORT`. P1 khởi động lại, đọc WAL, trở về READY, nhận quyết định và gửi ACK.

![P1 dừng sau khi ghi phiếu và phục hồi từ WAL](screenshots/participant-recovery.png)

**Coordinator dừng.** Ba participant ở READY, vẫn giữ khóa sau hạn chờ phiếu. Coordinator khởi động lại, thấy WAL chỉ có `START_2PC` nên hủy giao dịch và nhận đủ ba ACK.

![Các participant bị chặn ở READY, coordinator phục hồi](screenshots/recovery.png)

[Kết quả mười tình huống](evidence/results.json) · [WAL và trace của bốn tình huống trên](evidence)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
py -3.12 tools/check_evidence.py
```

40/40 kiểm thử đạt. Lệnh thứ hai đọc lại 16 tệp WAL trong `evidence/` và so với quyết định, dữ liệu cuối và thứ tự trong trace.
