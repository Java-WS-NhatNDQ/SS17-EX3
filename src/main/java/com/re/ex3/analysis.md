Phần 1 - Phân tích logic: Với yêu cầu 'chỉ người tạo ra một tác vụ mới được phép xóa tác 
vụ đó', các annotation @Secured hay @PreAuthorize nên được ưu tiên sử dụng? Giải thích sự 
khác biệt giữa chúng và lý do lựa chọn của bạn trong trường hợp này.

---
Trong trường hợp này, @PreAuthorize chắc chắn được ưu tiên sử dụng vượt trội so với @Secured.


Sự khác biệt giữa @Secured và @PreAuthorize:
1. @Secured:
   - @Secured là một annotation đơn giản được sử dụng để chỉ định các vai trò (roles) mà người dùng phải có để truy cập vào một phương thức hoặc tài nguyên cụ thể.
   - Nó chỉ hỗ trợ kiểm tra dựa trên vai trò và không cung cấp khả năng kiểm tra điều kiện phức tạp hơn.
   - Ví dụ: @Secured("ROLE_ADMIN") sẽ chỉ cho phép người dùng có vai trò ADMIN truy cập vào phương thức đó.
2. @PreAuthorize:
   - @PreAuthorize là một annotation mạnh mẽ hơn, cho phép kiểm tra điều kiện phức tạp hơn dựa trên biểu thức SpEL (Spring Expression Language).
   - Nó có thể kiểm tra các điều kiện dựa trên thuộc tính của người dùng, tham số phương thức, hoặc bất kỳ logic tùy chỉnh nào mà bạn muốn áp dụng
3. Lý do lựa chọn cho yêu cầu nghiệp vụ;

    - Trong trường hợp này, yêu cầu là "chỉ người tạo ra một tác vụ mới được phép xóa tác vụ đó". Điều này đòi hỏi kiểm tra điều kiện dựa trên thuộc tính của người dùng (người tạo ra tác vụ) và tham số phương thức (tác vụ cần xóa).
    - @PreAuthorize cho phép bạn viết một biểu thức SpEL để kiểm tra xem người dùng hiện tại có phải là người tạo ra tác vụ hay không, ví dụ: @PreAuthorize("#task.creator.username == authentication.name").
    - Vì vậy, @PreAuthorize là lựa chọn tốt hơn trong trường hợp này vì nó cung cấp khả năng kiểm tra điều kiện phức tạp và linh hoạt hơn so với @Secured.