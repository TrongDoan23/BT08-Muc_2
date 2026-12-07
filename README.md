# Category API - Spring Boot 3.1.5 + Swagger 3 (Java 17, SQL Server)

## Chạy trên VS Code
1. Cài extension: **Extension Pack for Java**, **Spring Boot Extension Pack**, **Lombok Annotations Support**.
2. Tạo database trống trong SQL Server: `CREATE DATABASE ShopDB;` (bảng tự tạo nhờ `ddl-auto=update`).
3. Bật TCP/IP port 1433 trong SQL Server Configuration Manager, sửa user/password trong `src/main/resources/application.properties`.
4. Mở `CategoryApiApplication.java` -> Run, hoặc `mvn spring-boot:run`.

## Địa chỉ
- Swagger UI: http://localhost:8080/swagger-ui.html
- API: GET /api/category, POST /api/category/getCategory, POST /api/category/addCategory,
  PUT /api/category/updateCategory, DELETE /api/category/deleteCategory
