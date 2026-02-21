# Thứ tự thực hiện công việc môn lập trình Window.

# Xây dựng nền tảng kiến trúc

- Hệ thống sử dụng kiến trcus MVVM
- Hệ thống phân chia ra thành các phần nhỏ gồm các services, repositories để trỏ đén CSDL , các file config dùng để cài đặt các config như CSDL ( SQLSERVER)
- VD Xậy dựng hệ thống CRUD nhằm thêm sửa xóa các tài khoản ( chức năng này dàng cho admin để thực hiện tạo , sửa , xóa tài khoản người dùng để đăng nhập vào hệ thông)
    - Xây dựng bảng Model dành cho entity Account.
    
    | AccountID | Int(Auto) |
    | --- | --- |
    | UserName | String |
    | Pasword | String |
    | Active | Boolean |
    | Archive | Boolean |
    | Description | Text |
    | CreateAt | DateTime |
    | UpdateAt | DateTime |
- Thực hiện Migration và Seed Data
    - Tạo Migration cho bảng Account sử dụng Entity Framework Core hoặc công cụ tương tự
    - Viết lệnh migration để tạo bảng trong CSDL:
        
        ```
        Add-Migration CreateAccountTable
        Update-Database
        ```
        
    - Tạo file Seed Data để thêm dữ liệu mẫu vào bảng Account
    
    ```
    // SeedData.cs
    using Microsoft.EntityFrameworkCore;
    using System;
    using System.Linq;
    using System.Security.Cryptography;
    using System.Text;
    
    public class SeedData
    {
        public static void Initialize(ApplicationDbContext context)
        {
            // Đảm bảo database đã được tạo
            context.Database.Migrate();
    
            // Kiểm tra nếu đã có dữ liệu thì không seed nữa
            if (context.Accounts.Any())
            {
                return;
            }
    
            // Tạo danh sách tài khoản mẫu
            var accounts = new[]
            {
                new Account
                {
                    UserName = "admin",
                    Password = HashPassword("Admin@123"),
                    Active = true,
                    Archive = false,
                    Description = "Tài khoản quản trị viên mặc định",
                    CreateAt = DateTime.Now,
                    UpdateAt = DateTime.Now
                },
                new Account
                {
                    UserName = "user1",
                    Password = HashPassword("User@123"),
                    Active = true,
                    Archive = false,
                    Description = "Tài khoản người dùng test 1",
                    CreateAt = DateTime.Now,
                    UpdateAt = DateTime.Now
                },
                new Account
                {
                    UserName = "user2",
                    Password = HashPassword("User@123"),
                    Active = true,
                    Archive = false,
                    Description = "Tài khoản người dùng test 2",
                    CreateAt = DateTime.Now,
                    UpdateAt = DateTime.Now
                },
                new Account
                {
                    UserName = "testuser",
                    Password = HashPassword("Test@123"),
                    Active = false,
                    Archive = false,
                    Description = "Tài khoản test không hoạt động",
                    CreateAt = DateTime.Now,
                    UpdateAt = DateTime.Now
                }
            };
    
            // Thêm dữ liệu vào database
            context.Accounts.AddRange(accounts);
            context.SaveChanges();
        }
    
        // Hàm mã hóa mật khẩu sử dụng SHA256
        private static string HashPassword(string password)
        {
            using (SHA256 sha256 = SHA256.Create())
            {
                byte[] bytes = sha256.ComputeHash(Encoding.UTF8.GetBytes(password));
                StringBuilder builder = new StringBuilder();
                foreach (byte b in bytes)
                {
                    builder.Append(b.ToString("x2"));
                }
                return builder.ToString();
            }
        }
    }
    ```
    
    ```
    // Program.cs hoặc Startup.cs
    // Gọi SeedData khi khởi động ứng dụng
    
    public class Program
    {
        public static void Main(string[] args)
        {
            var host = CreateHostBuilder(args).Build();
    
            // Seed dữ liệu
            using (var scope = host.Services.CreateScope())
            {
                var services = scope.ServiceProvider;
                try
                {
                    var context = services.GetRequiredService&lt;ApplicationDbContext&gt;();
                    SeedData.Initialize(context);
                }
                catch (Exception ex)
                {
                    var logger = services.GetRequiredService&lt;ILogger&lt;Program&gt;&gt;();
                    logger.LogError(ex, "Lỗi khi seed dữ liệu");
                }
            }
    
            host.Run();
        }
    
        public static IHostBuilder CreateHostBuilder(string[] args) =&gt;
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =&gt;
                {
                    webBuilder.UseStartup&lt;Startup&gt;();
                });
    }
    ```
    
    - Seed data nên bao gồm:
        - Tài khoản Admin mặc định
        - Một số tài khoản test để kiểm thử
        - Đảm bảo mã hóa mật khẩu trước khi seed
    - Kiểm tra kết nối CSDL và đảm bảo migration chạy thành công
    - Verify dữ liệu đã được seed đúng vào bảng Account