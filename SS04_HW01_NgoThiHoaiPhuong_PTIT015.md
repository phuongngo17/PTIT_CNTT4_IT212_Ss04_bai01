## Đáp án lựa chọn: **B**

---

## 1. Phân tích tại sao phương án B là prompt tối ưu nhất

Phương án B là lựa chọn tốt nhất vì nó chứa đầy đủ ​**5 thành phần quan trọng của một prompt hiệu quả**​: ​**Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc, Định dạng**​. Điều này giúp AI hiểu chính xác nhiệm vụ cần thực hiện, giảm nguy cơ sửa sai nghiệp vụ hoặc tạo ra code không phù hợp.

---

### 1. Vai trò (Role)

Trong phương án B:

> "Hãy đóng vai trò là một Java Senior Developer."

Đây là yếu tố quan trọng vì nó định hướng AI suy nghĩ như một lập trình viên có kinh nghiệm thay vì chỉ sửa code một cách máy móc.

Khi đóng vai trò Senior Developer, AI có xu hướng:

* Ưu tiên Clean Code.
* Quan tâm khả năng bảo trì.
* Không chỉ làm code ngắn hơn mà còn làm code dễ đọc hơn.
* Hiểu được nguyên tắc refactoring mà không thay đổi nghiệp vụ.

Ví dụ:

* Không chỉ thay thế `if-else`.
* Có thể áp dụng guard clauses, tách logic, đặt tên rõ ràng.

---

### 2. Mục tiêu (Goal)

Trong phương án B:

> "Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Mục tiêu được mô tả rất rõ.

AI biết chính xác cần làm gì:

* Loại bỏ nested if-else.
* Dùng return sớm.
* Giữ code dễ đọc hơn.

Ví dụ code ban đầu:

<pre class="overflow-visible! px-0!" data-start="1283" data-end="1398"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">if</span><span>(</span><span class="ͼ11">type</span><span class="ͼv">.</span><span class="ͼ11">equals</span><span>(</span><span class="ͼz">&#34;VIP&#34;</span><span>)){</span><br/><span>    </span><span class="ͼv">if</span><span>(</span><span class="ͼ11">amount</span><span> </span><span class="ͼv">&gt;</span><span> </span><span class="ͼy">1000</span><span>){</span><br/><span>        </span><span class="ͼv">if</span><span>(</span><span class="ͼ11">isHoliday</span><span>){</span><br/><span>            ...</span><br/><span>        }</span><br/><span>    }</span><br/><span>}</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Có thể chuyển thành:

<pre class="overflow-visible! px-0!" data-start="1422" data-end="1576"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">if</span><span> (</span><span class="ͼv">!</span><span class="ͼ11">type</span><span class="ͼv">.</span><span class="ͼ11">equals</span><span>(</span><span class="ͼz">&#34;VIP&#34;</span><span>) </span><span class="ͼv">&amp;&amp;</span><span> </span><span class="ͼ11">amount</span><span> </span><span class="ͼv">&lt;=</span><span> </span><span class="ͼy">500</span><span>) {</span><br/><span>    </span><span class="ͼv">return</span><span> </span><span class="ͼy">0</span><span>;</span><br/><span>}</span><br/><br/><span class="ͼv">if</span><span>(</span><span class="ͼ11">type</span><span class="ͼv">.</span><span class="ͼ11">equals</span><span>(</span><span class="ͼz">&#34;VIP&#34;</span><span>) </span><span class="ͼv">&amp;&amp;</span><span> </span><span class="ͼ11">amount</span><span> </span><span class="ͼv">&gt;</span><span> </span><span class="ͼy">1000</span><span> </span><span class="ͼv">&amp;&amp;</span><span> </span><span class="ͼ11">isHoliday</span><span>){</span><br/><span>    </span><span class="ͼv">return</span><span> </span><span class="ͼ11">amount</span><span> </span><span class="ͼv">*</span><span> </span><span class="ͼy">0.25</span><span>;</span><br/><span>}</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Như vậy cấu trúc trở nên phẳng hơn.

---

### 3. Ngữ cảnh (Context)

Phương án B cung cấp đầy đủ bối cảnh:

> "logic rẽ nhánh lồng nhau phức tạp của class DiscountService"

AI hiểu:

* Đây là code Java cũ.
* Có vấn đề về khả năng đọc.
* Cần refactor chứ không viết lại nghiệp vụ.

Nếu thiếu ngữ cảnh, AI có thể hiểu sai rằng cần tối ưu hiệu năng hoặc thay đổi kiến trúc.

---

### 4. Ràng buộc (Constraints)

Đây là phần quan trọng nhất của prompt.

Phương án B có:

> "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu"

và:

> "Không thay đổi kiểu dữ liệu đầu vào/đầu ra"

và:

> "Sử dụng Java 11"

Các ràng buộc này giúp tránh lỗi như:

* Đổi `double` sang `BigDecimal`.
* Đổi tham số hàm.
* Thay đổi phần trăm giảm giá.
* Dùng tính năng Java mới không tương thích.

Ví dụ:

Nghiệp vụ cũ:

VIP + trên 1000 + ngày lễ:

<pre class="overflow-visible! px-0!" data-start="2400" data-end="2425"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">amount</span><span> </span><span class="ͼv">*</span><span> </span><span class="ͼy">0.25</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

AI bắt buộc phải giữ nguyên.

---

### 5. Định dạng đầu ra (Output Format)

Phương án B yêu cầu:

> "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

Điều này giúp kết quả nhận được:

* Code có thể copy chạy được.
* Có giải thích.
* Không chỉ đưa ý tưởng chung chung.

---

# 2. Phân tích loại trừ các phương án còn lại

---

# Phương án A:

> "Tái cấu trúc code Java trên để nó đẹp hơn."

## Nhược điểm:

Prompt quá chung chung, thiếu nhiều thành phần quan trọng.

### Thiếu Vai trò

Không yêu cầu AI đóng vai trò chuyên gia.

AI có thể đưa ra cách sửa đơn giản nhưng chưa chắc đúng chuẩn Clean Code.

---

### Thiếu Mục tiêu cụ thể

"Đẹp hơn" là khái niệm không rõ.

AI có thể:

* Đổi tên biến.
* Format code.
* Tách hàm.
* Dùng design pattern.

Nhưng không chắc sử dụng guard clauses.

---

### Thiếu Ràng buộc

Không nói:

* Giữ nguyên nghiệp vụ.
* Giữ nguyên kiểu dữ liệu.
* Dùng Java phiên bản nào.

Nguy cơ:

AI có thể thay đổi logic:

Ví dụ:

Code cũ:

<pre class="overflow-visible! px-0!" data-start="3436" data-end="3464"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">if</span><span>(</span><span class="ͼ11">amount</span><span> </span><span class="ͼv">&gt;</span><span> </span><span class="ͼy">500</span><span>)</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

AI có thể sửa thành:

<pre class="overflow-visible! px-0!" data-start="3488" data-end="3517"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">if</span><span>(</span><span class="ͼ11">amount</span><span> </span><span class="ͼv">&gt;=</span><span> </span><span class="ͼy">500</span><span>)</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

làm sai nghiệp vụ.

---

### Thiếu Định dạng đầu ra

Không yêu cầu:

* Code hoàn chỉnh.
* Giải thích.

Kết quả có thể chỉ là mô tả lý thuyết.

---

# Phương án C:

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

## Nhược điểm:

Mặc dù có mục tiêu rõ hơn A nhưng không phù hợp với bài toán.

---

### Sai hướng kỹ thuật

Stream API trong Java dùng chủ yếu cho:

* Xử lý collection.
* Transform dữ liệu.
* Filter/map/reduce.

Ví dụ:

<pre class="overflow-visible! px-0!" data-start="4025" data-end="4081"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">list</span><span class="ͼv">.</span><span class="ͼ11">stream</span><span>()</span><br/><span>    </span><span class="ͼv">.</span><span class="ͼ11">filter</span><span>(...)</span><br/><span>    </span><span class="ͼv">.</span><span class="ͼ11">map</span><span>(...)</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Nhưng bài toán đang xử lý:

* Điều kiện nghiệp vụ.
* Logic tính toán.

Không có danh sách dữ liệu để xử lý.

Dùng Stream API sẽ làm code khó đọc hơn.

---

### Nguy cơ giảm khả năng bảo trì

Ví dụ AI có thể tạo:

<pre class="overflow-visible! px-0!" data-start="4296" data-end="4455"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼv">return</span><span> </span><span class="ͼ11">Arrays</span><span class="ͼv">.</span><span class="ͼ11">asList</span><span>(</span><br/><span>    </span><span class="ͼ11">condition1</span><span> </span><span class="ͼv">?</span><span> </span><span class="ͼ11">value1</span><span> : </span><span class="ͼy">null</span><span>,</span><br/><span>    </span><span class="ͼ11">condition2</span><span> </span><span class="ͼv">?</span><span> </span><span class="ͼ11">value2</span><span> : </span><span class="ͼy">null</span><br/><span>)</span><br/><span class="ͼv">.</span><span class="ͼ11">stream</span><span>()</span><br/><span class="ͼv">.</span><span class="ͼ11">filter</span><span>(</span><span class="ͼ11">Objects</span><span>::</span><span class="ͼ11">nonNull</span><span>)</span><br/><span class="ͼv">.</span><span class="ͼ11">findFirst</span><span>()</span><br/><span class="ͼv">.</span><span class="ͼ11">orElse</span><span>(</span><span class="ͼy">0</span><span>);</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>

Code ngắn hơn nhưng:

* Khó hiểu.
* Khó debug.
* Không đúng tinh thần Clean Code.

---

### Không yêu cầu giữ nguyên nghiệp vụ

Prompt C không nói:

* Không thay đổi logic.
* Không đổi input/output.

AI có thể tối ưu quá mức và gây lỗi.

