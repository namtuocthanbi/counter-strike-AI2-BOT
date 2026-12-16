❤ Ủng hộ tác giả (support me)
Game được làm bởi một người, miễn phí. Nếu bạn thấy vui, mời tác giả một ly cà phê:

Venmo: https://venmo.com/u/Tuyen-Pham-10
PayPal: https://www.paypal.me/TuyenPham319

# SMARTBOT AI2
## Advanced Artificial Intelligence Architecture for Counter-Strike 1.6

**Project:** SmartBot AI2  
**Platform:** Counter-Strike 1.6 – GoldSrc Engine  
**Architecture:** Multi-Layer Tactical AI + Navigation Intelligence + Adaptive Learning  
**Execution Engine:** YaPB  
**AI Advisor:** Qwen (Optional)

---

# 1. Introduction

SmartBot AI2 is an advanced artificial intelligence system designed to improve the intelligence, environmental awareness, and tactical behavior of bots in Counter-Strike 1.6.

Rather than relying exclusively on predefined behaviors such as patrolling, pathfinding, enemy detection, and attacking, AI2 aims to create a more intelligent system capable of:

- Understanding battlefield situations.
- Analyzing positions and potential threats.
- Learning and remembering map structures.
- Recording and adapting previously observed navigation routes.
- Selecting appropriate tactical strategies.
- Coordinating actions with teammates.
- Detecting stuck situations and finding alternative solutions.
- Adapting behavior based on changing match conditions.

The ultimate goal is to create bots that behave more like real human players: thinking before acting, cooperating with teammates, adapting their strategies, and avoiding repetitive or ineffective decisions.

# 2. AI2 Design Philosophy

AI2 is built around five fundamental principles.

### 2.1. Smart, Not Just Fast

Intelligent bots are not simply bots that move faster or shoot more accurately.

A truly intelligent bot should understand:

- When to attack.
- When to defend.
- When to retreat.
- When to support teammates.
- When to change routes.
- When to wait for a better opportunity.

### 2.2. Situational Awareness

Bots must evaluate their surroundings before making decisions.

Examples include:

- An enemy appearing ahead.
- A teammate engaging in combat.
- An area presenting a potential ambush threat.
- A route repeatedly resulting in failure.
- A mission requiring bomb protection or hostage rescue.

### 2.3. Adaptive Navigation

Bots should not depend entirely on fixed navigation routes.

The system should record previously traveled paths, detect obstacles, evaluate movement possibilities, and continuously improve its map knowledge through actual gameplay.

### 2.4. Team Intelligence

Each bot may have an individual responsibility while remaining part of a coordinated team strategy.

Not every bot should focus on the same target or follow the same route.

### 2.5. Non-Blocking Intelligence

AI analysis must never interrupt the bot's normal execution.

If the Qwen service becomes unavailable or responds slowly, AI2 must continue operating independently.

---

# 3. Overall Architecture

AI2 uses a distributed responsibility model consisting of three major components.

## 3.1. AI2 – Strategic Intelligence

AI2 serves as the central tactical coordination system.

Responsibilities:

- Analyze battlefield situations.
- Determine tactical objectives.
- Distribute tasks among bots.
- Select appropriate navigation routes.
- Adjust strategies as conditions change.
- Evaluate bot performance.

AI2 determines what bots should do and where they should go.

## 3.2. Qwen – Cognitive Advisor (Optional)

Qwen acts as an AI-powered cognitive advisor.

Its intended responsibilities include:

- Analyzing operational data.
- Detecting abnormal bot behavior.
- Suggesting solutions when bots become stuck.
- Evaluating ineffective navigation routes.
- Recommending tactical improvements.
- Assisting with map and Live Graph analysis.

Qwen does not directly control frame-by-frame bot movement.

All Qwen responses must be processed asynchronously. AI2 must remain operational even when Qwen is unavailable.

## 3.3. YaPB – Movement and Combat Execution

YaPB handles proven movement and combat execution systems.

Responsibilities:

- Pathfinding.
- Movement.
- Jumping.
- Velocity control.
- Collision handling.
- Combat execution.
- Weapon handling.
- Target engagement.

YaPB executes movement and combat based on objectives assigned by AI2.

This separation minimizes conflicts between multiple systems attempting to control the same bot.

---

# 4. Core Artificial Intelligence Algorithms

## 4.1. Environmental Perception

Bots must continuously collect information about their surrounding environment.

Important data includes:

- Current position.
- Movement direction.
- Obstacles.
- Terrain structure.
- Accessible paths.
- Teammate positions.
- Detected enemies.
- Current mission status.

The system uses environmental and visibility checks to determine what a bot can observe and where it can move.

Fundamental principle:

**Bots should make decisions based on information they can legitimately perceive within the game environment.**

No wallhacks or unauthorized enemy-position information should be used.

## 4.2. Navigation Intelligence

One of the most important components of AI2 is its navigation system.

Instead of relying exclusively on fixed routes, AI2 aims to combine:

- BSP Map Structure.
- Navigation Graph.
- Visibility Graph.
- Observed Routes.
- Remembered Edges.
- Live Graph.

### Navigation Graph

Represents the map as interconnected nodes and edges.

Each node represents a navigable position or an area that needs to be remembered.

Edges represent possible movement connections between positions.

### Visibility Graph

Records visibility relationships between different areas.

It helps bots evaluate:

- Visible areas.
- Positions with advantageous sightlines.
- Potentially dangerous approaches.
- Areas requiring additional caution.

Visibility and movement accessibility must be evaluated independently.

### Observed Routes

Records navigation routes that bots have actually traveled.

This allows the system to identify routes that have been validated through real movement.

### Remembered Edges

Stores previously observed connections between map positions.

This allows bots to reuse navigation knowledge instead of repeatedly exploring the same areas.

### Live Graph

Live Graph is a continuously updated data layer based on actual bot activity.

Its objectives include:

- Discovering additional routes.
- Detecting ineffective navigation paths.
- Improving pathfinding.
- Identifying locations that frequently cause movement failures.

**Important:** Scanner Graph serves as a discovery and analysis data source. It must not automatically replace the validated Navigation Graph.

## 4.3. Adaptive Pathfinding

AI2 evaluates navigation routes using multiple factors instead of simply choosing the shortest path.

A possible route evaluation model is:

\[
Cost(P)=
w_dD+
w_rR+
w_oO+
w_sS+
w_fF
\]

Where:

- D: Travel distance.
- R: Navigation risk.
- O: Obstacle interference.
- S: Execution difficulty.
- F: Previous route failure rate.
- w: Weight assigned to each factor.

Routes with lower costs should receive higher priority when they satisfy the current mission requirements.

For example:

A short route containing fences and difficult windows may be less effective than a slightly longer but safer alternative.

AI2 should evaluate actual navigation efficiency rather than blindly choosing the shortest route.

## 4.4. Anti-Stuck Intelligence

Bots should not continue repeating an action when it produces no meaningful progress.

The system should monitor:

- Bot position over time.
- Distance to the current objective.
- Movement progress.
- Collision frequency.
- Obstacle traversal attempts.
- Navigation route failures.

When a bot is detected as stuck, AI2 can:

1. Identify possible causes.
2. Evaluate the current navigation route.
3. Search for alternative Graph connections.
4. Consider
# SMARTBOT AI2
## Advanced Artificial Intelligence Architecture for Counter-Strike 1.6

**Project:** SmartBot AI2  
**Platform:** Counter-Strike 1.6 – GoldSrc Engine  
**Architecture:** Multi-Layer Tactical AI + Navigation Intelligence + Adaptive Learning  
**Execution Engine:** YaPB  
**AI Advisor:** Qwen (Optional)

---

# 1. Giới thiệu

SmartBot AI2 là hệ thống trí tuệ nhân tạo được phát triển nhằm nâng cấp khả năng tư duy, nhận thức và hành vi chiến thuật của BOT trong Counter-Strike 1.6.

Thay vì chỉ sử dụng các hành vi được lập trình sẵn như tuần tra, tìm đường, phát hiện đối thủ và tấn công, AI2 hướng đến việc xây dựng một hệ thống BOT có khả năng:

- Nhận biết tình huống chiến trường.
- Phân tích vị trí và nguy cơ.
- Ghi nhớ cấu trúc bản đồ.
- Học hỏi từ những tuyến đường đã di chuyển.
- Lựa chọn chiến thuật phù hợp.
- Phối hợp và hỗ trợ đồng đội.
- Phát hiện tình trạng mắc kẹt và tự tìm phương án khác.
- Điều chỉnh hành vi dựa trên diễn biến trận đấu.

Mục tiêu cuối cùng là tạo ra BOT có hành vi gần với người chơi thực tế: biết suy nghĩ trước khi hành động, biết phối hợp, biết thay đổi chiến thuật và không lặp lại những quyết định thiếu hiệu quả.

# 2. Triết lý thiết kế AI2

AI2 được xây dựng dựa trên năm nguyên tắc:

### 2.1. Smart, Not Just Fast

BOT thông minh không đồng nghĩa với BOT di chuyển nhanh hoặc bắn chính xác.

Một BOT tốt cần biết:
- Khi nào nên tấn công.
- Khi nào nên phòng thủ.
- Khi nào nên rút lui.
- Khi nào cần hỗ trợ đồng đội.
- Khi nào cần thay đổi tuyến đường.
- Khi nào nên chờ đợi cơ hội.

### 2.2. Situational Awareness

BOT phải đánh giá tình hình trước khi lựa chọn hành động.

Ví dụ:
- Đối phương xuất hiện ở phía trước.
- Đồng đội đang giao tranh.
- Khu vực có nguy cơ bị phục kích.
- Một tuyến đường đã nhiều lần thất bại.
- Nhiệm vụ cần ưu tiên bảo vệ bom hoặc giải cứu con tin.

### 2.3. Adaptive Navigation

BOT không nên phụ thuộc hoàn toàn vào những tuyến đường cố định.

Hệ thống cần có khả năng ghi nhận các tuyến đường, phát hiện vật cản, đánh giá khả năng di chuyển và cập nhật kiến thức bản đồ theo quá trình hoạt động.

### 2.4. Team Intelligence

Mỗi BOT có thể thực hiện nhiệm vụ riêng nhưng phải hoạt động trong chiến thuật chung của đội.

Không phải tất cả BOT đều cần tập trung vào một mục tiêu hoặc sử dụng cùng một tuyến đường.

### 2.5. Non-Blocking Intelligence

Các hoạt động phân tích AI không được làm gián đoạn quá trình điều khiển BOT.

Nếu hệ thống Qwen mất kết nối hoặc phản hồi chậm, AI2 vẫn phải hoạt động bình thường.

---

# 3. Kiến trúc tổng thể

AI2 sử dụng mô hình phân chia trách nhiệm giữa ba thành phần.

## 3.1. AI2 – Strategic Intelligence

AI2 là trung tâm điều phối chiến thuật.

Nhiệm vụ:
- Phân tích tình huống.
- Xác định mục tiêu chiến thuật.
- Phân phối nhiệm vụ cho BOT.
- Lựa chọn tuyến đường phù hợp.
- Điều chỉnh chiến thuật khi tình hình thay đổi.
- Theo dõi hiệu quả hoạt động của BOT.

AI2 quyết định BOT nên làm gì và hướng đến đâu.

## 3.2. Qwen – Cognitive Advisor (Optional)

Qwen đóng vai trò cố vấn trí tuệ nhân tạo.

Nhiệm vụ định hướng:
- Phân tích dữ liệu hoạt động.
- Phát hiện hành vi bất thường.
- Đề xuất giải pháp khi BOT bị mắc kẹt.
- Đánh giá tuyến đường kém hiệu quả.
- Đề xuất cải thiện chiến thuật.
- Hỗ trợ phân tích dữ liệu bản đồ và Live Graph.

Qwen không trực tiếp điều khiển chuyển động từng khung hình.

Các phản hồi của Qwen phải được xử lý bất đồng bộ. AI2 có quyền tiếp tục hoạt động nếu Qwen không phản hồi.

## 3.3. YaPB – Movement and Combat Execution

YaPB đảm nhiệm các hoạt động thực thi đã được kiểm chứng.

Nhiệm vụ:
- Pathfinding.
- Movement.
- Jump.
- Velocity.
- Collision handling.
- Combat execution.
- Weapon handling.
- Target engagement.

YaPB thực hiện chuyển động và chiến đấu theo các mục tiêu được AI2 phân phối.

Việc phân chia này giúp hạn chế xung đột giữa nhiều hệ thống cùng điều khiển một BOT.

---

# 4. Các thuật toán trí tuệ nhân tạo chính

## 4.1. Environmental Perception – Nhận thức môi trường

BOT cần thu thập thông tin từ môi trường trò chơi.

Các dữ liệu quan trọng:
- Vị trí hiện tại.
- Hướng di chuyển.
- Vật cản.
- Địa hình.
- Đường đi có thể tiếp cận.
- Vị trí đồng đội.
- Đối thủ được phát hiện.
- Trạng thái nhiệm vụ.

Hệ thống sử dụng các phương pháp kiểm tra môi trường và tầm nhìn để xác định những gì BOT có thể quan sát hoặc tiếp cận.

Nguyên tắc quan trọng:

**BOT chỉ được đưa ra quyết định dựa trên thông tin mà nó có thể hợp lý nhận biết trong trò chơi.**

Không sử dụng wallhack hoặc thông tin vị trí đối thủ không hợp lệ.

## 4.2. Navigation Intelligence – Trí tuệ điều hướng

Một trong những thành phần quan trọng nhất của AI2 là hệ thống điều hướng.

Thay vì chỉ dựa vào tuyến đường cố định, AI2 hướng đến việc kết hợp:

- BSP Map Structure.
- Navigation Graph.
- Visibility Graph.
- Observed Routes.
- Remembered Edges.
- Live Graph.

### Navigation Graph

Biểu diễn bản đồ thành các nút và liên kết.

Mỗi nút đại diện cho một vị trí có thể di chuyển hoặc một khu vực cần ghi nhớ.

Các liên kết biểu diễn khả năng di chuyển giữa những vị trí đó.

### Visibility Graph

Ghi nhận quan hệ quan sát giữa các khu vực.

Giúp BOT đánh giá:
- Khu vực có thể quan sát.
- Vị trí có tầm nhìn thuận lợi.
- Những hướng tiếp cận có nguy cơ.
- Khu vực cần thận trọng.

Visibility không đồng nghĩa với khả năng di chuyển. Hai thông tin này phải được đánh giá độc lập.

### Observed Routes

Ghi nhận những tuyến đường BOT đã thực sự di chuyển.

Thông tin này giúp hệ thống hiểu tuyến đường nào đã được kiểm chứng trong quá trình hoạt động.

### Remembered Edges

Lưu lại các kết nối đã được ghi nhận giữa những vị trí trên bản đồ.

Nhờ đó BOT có thể tận dụng kinh nghiệm di chuyển trước đó thay vì liên tục khám phá lại từ đầu.

### Live Graph

Live Graph là lớp dữ liệu cập nhật liên tục từ hoạt động thực tế.

Mục tiêu:
- Bổ sung những tuyến đường mới.
- Phát hiện đường đi không hiệu quả.
- Cải thiện khả năng tìm đường.
- Ghi nhận những vị trí thường xuyên gây mắc kẹt.

**Lưu ý:** Scanner Graph là nguồn dữ liệu khám phá và phân tích, không được tự động thay thế Navigation Graph đã được kiểm chứng.

## 4.3. Adaptive Pathfinding – Tìm đường thích nghi

AI2 cần đánh giá tuyến đường dựa trên nhiều yếu tố thay vì chỉ chọn đường ngắn nhất.

Một mô hình đánh giá tuyến đường có thể sử dụng:

\[
Cost(P)=
w_dD+
w_rR+
w_oO+
w_sS+
w_fF
\]

Trong đó:

- D: Khoảng cách di chuyển.
- R: Mức độ rủi ro.
- O: Mức độ cản trở.
- S: Độ khó khi thực hiện.
- F: Mức độ thất bại của tuyến đường trước đó.
- w: Trọng số của từng yếu tố.

Tuyến đường có chi phí thấp hơn sẽ được ưu tiên nếu đáp ứng điều kiện nhiệm vụ.

Ví dụ:

Một tuyến đường ngắn có hàng rào và cửa sổ khó vượt qua có thể kém hiệu quả hơn tuyến đường dài hơn nhưng an toàn.

AI2 cần đánh giá hiệu quả thực tế thay vì lựa chọn máy móc.

## 4.4. Anti-Stuck Intelligence – Chống mắc kẹt

BOT không nên tiếp tục lặp lại một hành động khi hành động đó không mang lại tiến triển.

Hệ thống cần theo dõi:
- Vị trí BOT theo thời gian.
- Khoảng cách đến mục tiêu.
- Tốc độ tiến triển.
- Số lần va chạm.
- Số lần thử vượt vật cản.
- Số lần tuyến đường thất bại.

Khi phát hiện BOT không tiến triển, AI2 có thể:

1. Xác định nguyên nhân có thể gây mắc kẹt.
2. Kiểm tra tuyến đường hiện tại.
3. Tìm một kết nối khác trong Graph.
4. Đề xuất hành động vượt vật cản nếu hợp lệ.
5. Yêu cầu đánh giá lại tuyến đường.
6. Chuyển sang phương án khác nếu cần thiết.

Không nên giải quyết mọi trường hợp mắc kẹt bằng cách tăng tốc độ hoặc nhảy liên tục.

## 4.5. Tactical Decision Engine – Bộ máy quyết định chiến thuật

AI2 đánh giá tình huống trước khi giao nhiệm vụ.

Các trạng thái chiến thuật có thể bao gồm:

- Attack.
- Defend.
- Support.
- Retreat.
- Patrol.
- Explore.
- Rescue.
- Escort.
- Plant Bomb.
- Defuse Bomb.

Quyết định cần dựa trên:
- Nhiệm vụ của đội.
- Số lượng đồng đội.
- Tình trạng giao tranh.
- Khu vực kiểm soát.
- Tuyến đường hiện có.
- Mức độ nguy hiểm.
- Trạng thái cá nhân của BOT.

Ví dụ:

Khi đồng đội đang giao tranh, một BOT có thể tấn công trực tiếp trong khi BOT khác chọn tuyến đường vòng để hỗ trợ.

Điều này tạo ra hành vi phối hợp thay vì toàn đội cùng lao vào một vị trí.

## 4.6. Team Coordination – Phối hợp đồng đội

AI2 phân phối nhiệm vụ dựa trên vai trò chiến thuật.

Các vai trò có thể bao gồm:

| Vai trò | Nhiệm vụ |
|---|---|
| Attacker | Tiếp cận và tấn công |
| Defender | Bảo vệ khu vực |
| Support | Hỗ trợ đồng đội |
| Scout | Khám phá tuyến đường |
| Flanker | Tiếp cận từ hướng khác |
| Objective | Thực hiện nhiệm vụ chính |

Không nên để tất cả BOT cùng sử dụng một tuyến đường nếu có những phương án tiếp cận khác tốt hơn.

Việc phân phối nhiệm vụ cần có giới hạn để tránh thay đổi mục tiêu liên tục hoặc khiến BOT di chuyển thiếu ổn định.

## 4.7. Combat Intelligence – Trí tuệ chiến đấu

AI2 hướng đến cải thiện cách BOT sử dụng khả năng chiến đấu sẵn có.

Các yếu tố cần đánh giá:
- Khoảng cách đối thủ.
- Khả năng nhìn thấy mục tiêu.
- Loại vũ khí.
- Lượng đạn.
- Máu hiện tại.
- Vị trí chiến đấu.
- Đồng đội xung quanh.
- Khả năng tiếp cận và rút lui.

Các hành vi cần hướng đến:
- Lựa chọn thời điểm giao tranh hợp lý.
- Biết tận dụng vật che chắn.
- Không sử dụng dao khi đang có súng phù hợp.
- Biết hỗ trợ đồng đội.
- Biết thay đổi vị trí khi bất lợi.
- Sử dụng nhiều loại vũ khí phù hợp tình huống.

AI2 không nên biến BOT thành một hệ thống bắn chính xác tuyệt đối.

Độ khó của trò chơi nên chủ yếu điều chỉnh độ chính xác và xác suất trúng đạn, không làm mất đi khả năng tư duy chiến thuật.

---

# 5. Quy trình hoạt động của AI2

Một chu trình xử lý chiến thuật có thể được mô tả như sau:

1. **Observe:** Thu thập thông tin môi trường.
2. **Understand:** Đánh giá tình trạng BOT và chiến trường.
3. **Analyze:** Phân tích mục tiêu, nguy cơ và tuyến đường.
4. **Decide:** Lựa chọn hành động chiến thuật.
5. **Assign:** Phân phối nhiệm vụ cho BOT.
6. **Execute:** YaPB thực hiện chuyển động và chiến đấu.
7. **Evaluate:** Đánh giá kết quả thực tế.
8. **Learn:** Cập nhật dữ liệu Graph và kinh nghiệm hoạt động.

Chu trình được lặp lại liên tục nhưng không cần thực hiện mọi phép tính nặng ở mỗi frame.

Các tác vụ nên được phân chia theo mức độ ưu tiên và tần suất cập nhật.

---

# 6. Asynchronous AI – Xử lý AI bất đồng bộ

Qwen có thể cần thời gian để phân tích dữ liệu.

Do đó AI2 không được chờ Qwen trả lời mới cho phép BOT hoạt động.

Nguyên tắc:
- BOT luôn có khả năng hoạt động độc lập.
- AI2 duy trì quyền điều phối chiến thuật.
- Qwen chỉ cung cấp đề xuất.
- Phản hồi cũ phải được kiểm tra trước khi sử dụng.
- Không áp dụng đề xuất đã hết giá trị.
- Nếu Qwen mất kết nối, AI2 tiếp tục hoạt động.

Đây là nguyên tắc quan trọng để bảo đảm tính ổn định và hiệu năng của hệ thống.

---

# 7. Performance Optimization – Tối ưu hiệu năng

AI2 được thiết kế để hoạt động trên nền tảng GoldSrc vốn có giới hạn tài nguyên.

Các nguyên tắc tối ưu:

- Hạn chế kiểm tra môi trường trùng lặp.
- Tái sử dụng dữ liệu Graph đã có.
- Không tính toán lại những thông tin chưa thay đổi.
- Phân chia tác vụ theo chu kỳ.
- Giới hạn các phép kiểm tra tầm nhìn không cần thiết.
- Không thực hiện phân tích chiến thuật nặng trong mỗi frame.
- Tách biệt AI Advisor khỏi vòng lặp điều khiển BOT.

Đặc biệt, các hàm kiểm tra địa hình và tầm nhìn như free() và visible() cần được tối ưu cẩn thận.

Tối ưu không được làm giảm độ chính xác của việc nhận diện vật cản, khả năng quan sát hoặc tính đúng đắn của quyết định di chuyển.

---

# 8. Mục tiêu phát triển

AI2 hướng đến những cấp độ phát triển sau:

### Phase 1 – Intelligent Foundation
- Nhận thức môi trường.
- Navigation Graph.
- Phân phối nhiệm vụ.
- Điều phối chuyển động.
- Chống mắc kẹt cơ bản.

### Phase 2 – Adaptive Navigation
- Live Graph.
- Ghi nhớ tuyến đường.
- Khám phá bản đồ.
- Phân tích đường đi thất bại.
- Thích nghi với vật cản.

### Phase 3 – Tactical Intelligence
- Phối hợp nhiều BOT.
- Tấn công và phòng thủ linh hoạt.
- Phân phối vai trò.
- Hỗ trợ đồng đội.
- Thích nghi với tình hình chiến trường.

### Phase 4 – Cognitive AI Integration
- Tích hợp Qwen.
- Phân tích log.
- Phát hiện hành vi bất thường.
- Đề xuất cải thiện chiến thuật.
- Hỗ trợ phát triển Navigation Intelligence.

Các Phase trên là lộ trình kiến trúc, không phải xác nhận rằng tất cả tính năng đã hoàn thiện.

---

# 9. Những nguyên tắc không được phá vỡ

1. Không làm mất khả năng chiến đấu gốc của YaPB.
2. Không để nhiều hệ thống cùng tranh quyền điều khiển chuyển động.
3. Không để Qwen làm BOT đứng chờ.
4. Không sử dụng thông tin đối thủ mà BOT không thể hợp lý nhận biết.
5. Không thay thế dữ liệu Navigation đã kiểm chứng bằng dữ liệu khám phá chưa xác nhận.
6. Không sử dụng nhảy hoặc tăng tốc làm giải pháp cho mọi vấn đề điều hướng.
7. Không làm giảm FPS để đổi lấy những tính toán AI không cần thiết.
8. Không thay đổi cơ chế gameplay và tài nguyên nguyên bản của Counter-Strike 1.6 nếu không có yêu cầu.

---

# 10. Kết luận

SmartBot AI2 không hướng đến việc tạo ra những BOT chỉ biết chạy nhanh và bắn giỏi.

Mục tiêu là xây dựng một hệ thống trí tuệ nhân tạo có khả năng nhận thức môi trường, hiểu nhiệm vụ, ghi nhớ kinh nghiệm, đánh giá nguy cơ và phối hợp với đồng đội.

Sự kết hợp giữa:

- AI2 – Strategic Intelligence.
- Qwen – Cognitive Advisor.
- YaPB – Movement and Combat Execution.

tạo thành kiến trúc nhiều lớp, trong đó mỗi thành phần có nhiệm vụ rõ ràng và không xung đột quyền điều khiển.

**SmartBot AI2 – Making Bots Think, Adapt and Fight Smarter.**

*Intelligence is not about how fast a bot moves, but how intelligently it decides what to do next.*
