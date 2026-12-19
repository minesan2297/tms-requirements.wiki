# Traceability Matrix — TMS

Ma trận truy vết hai chiều (**NEED → FEAT → UC → SUPL**) cho dự án **Hệ thống Quản lý Đào tạo (TMS — ICTU, môn AMS331)**.

> Tự động kiểm tra liên kết UC → FEAT định kỳ hàng tuần (9h sáng thứ Hai UTC) bởi GitHub Actions workflow [`check-traceability.yml`](https://github.com/minesan2297/tms-requirements/actions/workflows/check-traceability.yml).

| REQ ID | NEED | FEAT | UC | SUPL | Status | Sprint |
|--------|------|------|----|------|--------|--------|
| [#8](https://github.com/minesan2297/tms-requirements/issues/8) | NEED-01 | --- | --- | --- | Backlog | Sprint 0 (Phase 1 — MVP) |
| [#9](https://github.com/minesan2297/tms-requirements/issues/9) | NEED-02 | --- | --- | --- | In Analysis | Sprint 0 (Phase 2 — Enhanced) |
| [#5](https://github.com/minesan2297/tms-requirements/issues/5) | NEED-01 | FEAT-01 | --- | --- | Specified | Sprint 1 (Phase 1 — MVP) |
| [#6](https://github.com/minesan2297/tms-requirements/issues/6) | NEED-01 | FEAT-02 | --- | --- | In Analysis | Sprint 1 (Phase 1 — MVP) |
| [#7](https://github.com/minesan2297/tms-requirements/issues/7) | NEED-01 | FEAT-04 | --- | --- | Specified | Sprint 1 (Phase 1 — MVP) |
| [#1](https://github.com/minesan2297/tms-requirements/issues/1) | NEED-01 | FEAT-01 | UC-DK-01 | --- | Specified | Sprint 1 (Phase 1 — MVP) |
| [#2](https://github.com/minesan2297/tms-requirements/issues/2) | NEED-01 | FEAT-01 | UC-DK-02 | --- | Specified | Sprint 1 (Phase 1 — MVP) |
| [#3](https://github.com/minesan2297/tms-requirements/issues/3) | NEED-01, NEED-02 | FEAT-01 | UC-DK-03 | --- | Done (PR [#10](https://github.com/minesan2297/tms-requirements/pull/10)) | Sprint 2 (Phase 2 — Enhanced) |
| [#4](https://github.com/minesan2297/tms-requirements/issues/4) | NEED-01 | FEAT-01, FEAT-02 | UC-DK-01, UC-DK-02 | SUPL-P-01 | Specified | Sprint 1 (Phase 1 — MVP) |

## Tóm tắt liên kết truy vết
- **NEED-01 (#8)** → Task List gồm: `FEAT-01 (#5)`, `FEAT-02 (#6)`, `FEAT-04 (#7)`.
- **FEAT-01 (#5)** → Task List gồm: `UC-DK-01 (#1)`, `UC-DK-02 (#2)`, `UC-DK-03 (#3)`; phụ thuộc `FEAT-04 (#7)` và `FEAT-00`.
- **FEAT-02 (#6)** → Phụ thuộc `FEAT-04 (#7)`; liên quan hiệu năng `SUPL-P-01 (#4)`.
- **UC-DK-01 (#1), UC-DK-02 (#2), UC-DK-03 (#3)** → Đều có `FEAT ID: FEAT-01` và mention `#5`, `#8`.
- **UC-DK-03 (#3)** → Đã hoàn thành đặc tả qua PR [#10](https://github.com/minesan2297/tms-requirements/pull/10) (`Closes #3`), issue tự động đóng và nằm ở cột **Done**.
- **SUPL-P-01 (#4)** → Liên kết `FEAT-01 (#5)`, `FEAT-02 (#6)`, `UC-DK-01 (#1)`, `UC-DK-02 (#2)` (tiêu chuẩn JMeter: 5.000 CCU, TB ≤ 2s, p95 ≤ 3s).

## Tham chiếu nhanh
- [Kanban Board — TMS Requirement Tracker](https://github.com/users/minesan2297/projects/1)
- [Repository README](https://github.com/minesan2297/tms-requirements#readme)
- [Check Traceability Workflow Run #50432303534](https://github.com/minesan2297/tms-requirements/actions/runs/50432303534)
