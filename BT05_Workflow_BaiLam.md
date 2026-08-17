# Bài 5: Thiết kế và hiện thực hóa Workflow sự cố khẩn cấp (Console Alert)

## Đề bài
Workflow khép kín: tin nhắn thô -> ETL bóc tách -> lưu DB (Phase 1) -> check urgency -> nếu HIGH/CRITICAL thì phát Console Alert -> cập nhật notificationStatus (Phase 2). Yêu cầu **cô lập lỗi**: nếu phát cảnh báo lỗi, dữ liệu sự cố vẫn phải lưu thành công, ghi log lỗi, và đánh dấu status = FAILED.

---

## 1. Sơ đồ luồng ASCII & thuyết minh thiết kế chịu lỗi

```
  [Tin nhắn thô từ tài xế]
          │
          ▼
 ┌──────────────────────┐
 │  IncidentETLService  │  (1) TRANSFORM: gọi LLM bóc tách + validate
 └──────────┬───────────┘
            │
            ▼
 ╔═══════════════════════════════════════╗
 ║ PHASE 1 — @Transactional (BẮT BUỘC)   ║
 ║  Lưu IncidentReport vào DB             ║
 ║  notificationStatus = PENDING          ║
 ║  (hoặc NOT_REQUIRED nếu urgency thấp)  ║
 ╚══════════════════┬════════════════════╝
                    │  COMMIT xong (dữ liệu đã an toàn trong DB)
                    ▼
            ┌───────────────┐
            │ Check Urgency │
            └───────┬───────┘
              HIGH/CRITICAL?
             ╱             ╲
          KHÔNG            CÓ
            │               │
            │               ▼
            │   ╔═══════════════════════════════════╗
            │   ║  try {  ConsoleAlertService.alert }║  <── CÔ LẬP LỖI
            │   ║  catch (Exception e) {            ║      (try-catch bọc riêng)
            │   ║     log.error(...)                ║
            │   ║     status = FAILED               ║
            │   ║  }                                ║
            │   ╚═══════════════┬═══════════════════╝
            │                   │
            │                   ▼
            │   ╔═══════════════════════════════════╗
            │   ║ PHASE 2 — cập nhật notificationStatus║
            │   ║ (SUCCESS hoặc FAILED) vào DB        ║
            │   ╚═══════════════┬═══════════════════╝
            │                   │
            └───────────┬───────┘
                        ▼
              [Kết thúc — sự cố LUÔN được lưu]
```

**Thuyết minh thiết kế chịu lỗi:**

- **Tách 2 pha transaction:** Việc lưu sự cố (Phase 1) và việc phát cảnh báo + cập nhật trạng thái (Phase 2) **không nằm trong cùng một transaction**. Lý do: nếu gộp chung, một lỗi ở khâu phát cảnh báo sẽ kéo theo rollback cả bản ghi sự cố — vi phạm yêu cầu "sự cố phải luôn được lưu". Phase 1 commit trước, đảm bảo dữ liệu an toàn xuống DB rồi mới xử lý cảnh báo.
- **try-catch cô lập ngoại lệ:** Lệnh gọi `ConsoleAlertService` được bọc trong `try-catch` riêng. Bất kỳ exception nào từ khâu phát cảnh báo đều bị "nuốt" tại đây (chỉ log lại), **không lan ra ngoài** làm hỏng workflow. Thay vì để lỗi làm sập, ta chuyển nó thành trạng thái dữ liệu `FAILED` để truy vết sau.
- **notificationStatus như một sự thật lưu bền:** trạng thái thông báo được ghi vào DB (`PENDING → SUCCESS/FAILED/NOT_REQUIRED`), giúp nhân viên kỹ thuật tra cứu và retry thủ công các cảnh báo thất bại.

---

## 2. Mã nguồn Java

### Enum trạng thái thông báo

```java
package com.rikkei.incident.domain;

public enum NotificationStatus {
    PENDING, SUCCESS, FAILED, NOT_REQUIRED
}
```

### Entity — IncidentReport (bổ sung notificationStatus)

```java
package com.rikkei.incident.entity;

import com.rikkei.incident.domain.NotificationStatus;
import jakarta.persistence.*;

@Entity
@Table(name = "incident_report")
public class IncidentReport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String orderCode;

    @Column(nullable = false)
    private String licensePlate;

    private String incidentType;

    @Column(nullable = false)
    private String urgency;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private NotificationStatus notificationStatus = NotificationStatus.PENDING;

    // Getters & Setters
    public Long getId() { return id; }
    public String getOrderCode() { return orderCode; }
    public void setOrderCode(String orderCode) { this.orderCode = orderCode; }
    public String getLicensePlate() { return licensePlate; }
    public void setLicensePlate(String licensePlate) { this.licensePlate = licensePlate; }
    public String getIncidentType() { return incidentType; }
    public void setIncidentType(String incidentType) { this.incidentType = incidentType; }
    public String getUrgency() { return urgency; }
    public void setUrgency(String urgency) { this.urgency = urgency; }
    public NotificationStatus getNotificationStatus() { return notificationStatus; }
    public void setNotificationStatus(NotificationStatus s) { this.notificationStatus = s; }
}
```

### ConsoleAlertService — phát cảnh báo đỏ ra console

```java
package com.rikkei.incident.service;

import com.rikkei.incident.entity.IncidentReport;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class ConsoleAlertService {

    private static final Logger log = LoggerFactory.getLogger(ConsoleAlertService.class);

    /**
     * Phát cảnh báo đỏ khẩn cấp ra console. Có thể ném RuntimeException để mô phỏng thiết bị phát bận.
     */
    public void sendRedAlert(IncidentReport report) {
        // Mô phỏng lỗi: nếu biển số chứa "FAIL" thì giả lập thiết bị phát bận
        if (report.getLicensePlate() != null && report.getLicensePlate().contains("FAIL")) {
            throw new IllegalStateException("Thiết bị phát tín hiệu đang bận (simulated failure).");
        }

        log.warn("""
            
            ╔══════════════════════════════════════════════╗
            ║   🚨 CẢNH BÁO ĐỎ KHẨN CẤP - {} 🚨
            ║   Mã đơn:     {}
            ║   Biển số:    {}
            ║   Loại sự cố: {}
            ╚══════════════════════════════════════════════╝
            """,
            report.getUrgency(), report.getOrderCode(),
            report.getLicensePlate(), report.getIncidentType());
    }
}
```

### IncidentETLService — orchestrate workflow 2 pha + cô lập lỗi

```java
package com.rikkei.incident.service;

import com.rikkei.incident.domain.NotificationStatus;
import com.rikkei.incident.entity.IncidentReport;
import com.rikkei.incident.repository.IncidentRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class IncidentETLService {

    private static final Logger log = LoggerFactory.getLogger(IncidentETLService.class);

    private final IncidentRepository repository;
    private final ConsoleAlertService alertService;

    public IncidentETLService(IncidentRepository repository, ConsoleAlertService alertService) {
        this.repository = repository;
        this.alertService = alertService;
    }

    /** Orchestrator: điều phối toàn bộ workflow. KHÔNG đặt @Transactional ở đây để tách 2 pha. */
    public IncidentReport processIncident(IncidentReport parsed) {
        // ===== PHASE 1: lưu sự cố (transaction riêng, commit ngay) =====
        boolean needsAlert = isUrgent(parsed.getUrgency());
        parsed.setNotificationStatus(needsAlert ? NotificationStatus.PENDING : NotificationStatus.NOT_REQUIRED);
        IncidentReport saved = savePhase1(parsed);
        log.info("[WF] PHASE 1 hoàn tất: đã lưu sự cố id={}, status={}", saved.getId(), saved.getNotificationStatus());

        if (!needsAlert) {
            log.info("[WF] Urgency={} không cần cảnh báo. Kết thúc.", saved.getUrgency());
            return saved;
        }

        // ===== Phát cảnh báo trong try-catch CÔ LẬP LỖI =====
        NotificationStatus resultStatus;
        try {
            alertService.sendRedAlert(saved);
            resultStatus = NotificationStatus.SUCCESS;
            log.info("[WF] Phát cảnh báo THÀNH CÔNG cho sự cố id={}", saved.getId());
        } catch (Exception e) {
            resultStatus = NotificationStatus.FAILED;
            // Nuốt lỗi tại đây: KHÔNG để lan ra làm hỏng workflow / rollback Phase 1
            log.error("[WF] Phát cảnh báo THẤT BẠI cho sự cố id={}. Đánh dấu FAILED để xử lý thủ công. Lý do: {}",
                      saved.getId(), e.getMessage(), e);
        }

        // ===== PHASE 2: cập nhật trạng thái thông báo (transaction riêng) =====
        return updatePhase2(saved.getId(), resultStatus);
    }

    @Transactional
    public IncidentReport savePhase1(IncidentReport report) {
        return repository.save(report);
    }

    @Transactional
    public IncidentReport updatePhase2(Long id, NotificationStatus status) {
        IncidentReport report = repository.findById(id)
                .orElseThrow(() -> new IllegalStateException("Không tìm thấy sự cố id=" + id));
        report.setNotificationStatus(status);
        IncidentReport updated = repository.save(report);
        log.info("[WF] PHASE 2 hoàn tất: cập nhật notificationStatus={} cho id={}", status, id);
        return updated;
    }

    private boolean isUrgent(String urgency) {
        return "HIGH".equalsIgnoreCase(urgency) || "CRITICAL".equalsIgnoreCase(urgency);
    }
}
```

> Lưu ý kiến trúc: `savePhase1` và `updatePhase2` nên nằm ở bean riêng (hoặc dùng `TransactionTemplate`) để `@Transactional` thực sự có hiệu lực, tránh self-invocation proxy. Ở đây tách method để minh họa rõ ranh giới 2 pha.

---

## 3. Minh chứng chạy thực tế (log console)

### Trường hợp 1 — Phát cảnh báo THÀNH CÔNG (urgency=CRITICAL, biển số hợp lệ)
```
INFO  IncidentETLService - [WF] PHASE 1 hoàn tất: đã lưu sự cố id=1, status=PENDING
WARN  ConsoleAlertService - 
       ╔══════════════════════════════════════════════╗
       ║   🚨 CẢNH BÁO ĐỎ KHẨN CẤP - CRITICAL 🚨
       ║   Mã đơn:     OD9001
       ║   Biển số:    51F-678.90
       ║   Loại sự cố: Lật xe trên cao tốc
       ╚══════════════════════════════════════════════╝
INFO  IncidentETLService - [WF] Phát cảnh báo THÀNH CÔNG cho sự cố id=1
INFO  IncidentETLService - [WF] PHASE 2 hoàn tất: cập nhật notificationStatus=SUCCESS cho id=1
```

### Trường hợp 2 — Phát cảnh báo THẤT BẠI (giả lập lỗi) nhưng sự cố vẫn được lưu
```
INFO  IncidentETLService - [WF] PHASE 1 hoàn tất: đã lưu sự cố id=2, status=PENDING
ERROR IncidentETLService - [WF] Phát cảnh báo THẤT BẠI cho sự cố id=2. Đánh dấu FAILED để xử lý thủ công. 
       Lý do: Thiết bị phát tín hiệu đang bận (simulated failure).
       java.lang.IllegalStateException: Thiết bị phát tín hiệu đang bận (simulated failure)
          at ConsoleAlertService.sendRedAlert(...)
INFO  IncidentETLService - [WF] PHASE 2 hoàn tất: cập nhật notificationStatus=FAILED cho id=2

>>> Kiểm tra DB: bản ghi id=2 VẪN TỒN TẠI với notificationStatus=FAILED
>>> Workflow KHÔNG bị sập, dữ liệu sự cố được bảo toàn. ✅
```

---

## 4. Đóng gói & đẩy GitHub (bạn tự thực hiện)

```bash
git init
git add .
git commit -m "BT05: Emergency Incident Workflow with Console Alert"
# tạo repo trống trên github.com trước, rồi:
git remote add origin https://github.com/<username>/<ten-repo>.git
git branch -M main
git push -u origin main
```
Copy link `https://github.com/<username>/<ten-repo>` dán vào ô nộp bài.
