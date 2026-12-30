# Tillegal

Hệ thống tư vấn pháp lý Việt Nam: đặt câu hỏi, hệ thống truy xuất văn bản pháp luật (VBPL), kiểm chứng trích dẫn và trả lời có căn cứ.

## Cấu trúc

Repo này là **repo chính thức của dự án**, chứa tài liệu dự án và tham chiếu 3 service repositories bằng git submodules:

| Thành phần | Repo | Vai trò |
|---|---|---|
| AI Service | [tillegal-ai](./tillegal-ai) | FastAPI + LangGraph: tư vấn pháp lý, crawl VBPL, RAG trên Supabase |
| Backend | [tillegal-be](./tillegal-be) | .NET 10 (Clean Architecture + DDD): API chính, auth, gateway tới AI Service |
| Frontend | [tillegal-fe](./tillegal-fe) | React + TypeScript + Vite + Tailwind: giao diện chat |

Tài liệu dự án (BRS, SRS, kiến trúc, hướng dẫn cài đặt, acceptance) nằm trong [.docs](./.docs).

## Clone đầy đủ

```bash
git clone --recurse-submodules https://github.com/Legally-Illigal/Tillegal.git
```

Hoặc với repo đã clone:

```bash
git submodule update --init --recursive
```

## Cập nhật submodules về main mới nhất

```bash
git submodule update --remote
git add tillegal-ai tillegal-be tillegal-fe
git commit -m "chore: bump submodules"
```

Cách chạy từng thành phần xem README của repo tương ứng.
