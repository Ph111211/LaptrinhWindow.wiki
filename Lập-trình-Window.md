# Lập trình Window

- Dự án sử dụng kiến trúc MVVM
- Dự án làm về quản lý Rạp chiếu phim
- Sử dụng Winform kéo thả làm giao diện
- Sử SQL Server làm DB
- chia kiến trúc dự án chức năng ra thành các features
- Dùng .Net 10.0

## Kiến trúc thư mục dự án

```
CinemaManagement/
│
├── Models/                          # Lớp Models (Data Layer)
│   ├── Entities/
│   │   ├── Movie.cs
│   │   ├── Cinema.cs
│   │   ├── Showtime.cs
│   │   ├── Ticket.cs
│   │   └── Customer.cs
│   └── Database/
│       └── CinemaDbContext.cs      # Context kết nối SQL Server
│
├── ViewModels/                      # Lớp ViewModels (Business Logic)
│   ├── BaseViewModel.cs            # Base class cho các ViewModel
│   ├── MovieManagementViewModel.cs
│   ├── CinemaManagementViewModel.cs
│   ├── ShowtimeManagementViewModel.cs
│   ├── TicketManagementViewModel.cs
│   └── CustomerManagementViewModel.cs
│
├── Views/                           # Lớp Views (UI Layer - WinForms)
│   ├── MainForm.cs
│   ├── MovieManagementForm.cs
│   ├── CinemaManagementForm.cs
│   ├── ShowtimeManagementForm.cs
│   ├── TicketManagementForm.cs
│   └── CustomerManagementForm.cs
│
├── Features/                        # Các Features độc lập
│   ├── MovieManagement/
│   │   ├── MovieService.cs
│   │   └── MovieRepository.cs
│   ├── CinemaManagement/
│   │   ├── CinemaService.cs
│   │   └── CinemaRepository.cs
│   ├── ShowtimeManagement/
│   │   ├── ShowtimeService.cs
│   │   └── ShowtimeRepository.cs
│   ├── TicketManagement/
│   │   ├── TicketService.cs
│   │   └── TicketRepository.cs
│   └── CustomerManagement/
│       ├── CustomerService.cs
│       └── CustomerRepository.cs
│
├── Services/                        # Các Services chung
│   ├── DatabaseService.cs
│   └── ValidationService.cs
│
├── Helpers/                         # Các class hỗ trợ
│   ├── CommandBase.cs              # ICommand implementation
│   ├── ObservableObject.cs         # INotifyPropertyChanged implementation
│   └── DialogHelper.cs
│
├── Resources/                       # Tài nguyên (images, icons)
│   └── Images/
│
└── App.config                       # Cấu hình kết nối database
```

## Giải thích cấu trúc

- **Models:** Chứa các entity classes và database context để làm việc với SQL Server
- **ViewModels:** Chứa business logic, xử lý dữ liệu và binding với Views theo pattern MVVM
- **Views:** Các WinForms được thiết kế bằng kéo thả, hiển thị UI và binding với ViewModels
- **Features:** Mỗi feature có Service (business logic) và Repository (data access) riêng
- **Services:** Các services dùng chung cho toàn dự án
- **Helpers:** Các class hỗ trợ cho việc implement MVVM pattern

## Các chức năng chính của ứng dụng

### 1. Quản lý Phim (Movie Management)

- **Thêm phim mới:** Nhập thông tin phim như tên, thể loại, thời lượng, đạo diễn, mô tả
- **Sửa thông tin phim:** Cập nhật các thông tin của phim đã có
- **Xóa phim:** Xóa phim khỏi hệ thống
- **Tìm kiếm phim:** Tìm kiếm phim theo tên, thể loại hoặc các tiêu chí khác
- **Xem danh sách phim:** Hiển thị toàn bộ danh sách phim trong hệ thống

### 2. Quản lý Rạp Chiếu Phim (Cinema Management)

- **Thêm rạp mới:** Tạo mới rạp chiếu phim với thông tin địa chỉ, số phòng chiếu
- **Quản lý phòng chiếu:** Thêm, sửa, xóa các phòng chiếu trong rạp
- **Quản lý ghế ngồi:** Cấu hình số lượng ghế, loại ghế cho từng phòng chiếu
- **Cập nhật thông tin rạp:** Sửa đổi thông tin rạp như tên, địa chỉ, số điện thoại

### 3. Quản lý Suất Chiếu (Showtime Management)

- **Tạo suất chiếu:** Lên lịch chiếu phim với thông tin phim, rạp, phòng chiếu, giờ chiếu
- **Sửa suất chiếu:** Thay đổi thời gian hoặc phòng chiếu
- **Hủy suất chiếu:** Hủy các suất chiếu khi cần thiết
- **Xem lịch chiếu:** Hiển thị lịch chiếu theo ngày, tuần hoặc tháng
- **Kiểm tra trạng thái suất chiếu:** Xem số ghế còn trống, đã đặt cho mỗi suất

### 4. Quản lý Vé (Ticket Management)

- **Đặt vé:** Cho phép đặt vé cho khách hàng với các thông tin suất chiếu, ghế ngồi
- **Hủy vé:** Hủy vé đã đặt và hoàn tiền
- **In vé:** Xuất thông tin vé để in hoặc gửi email
- **Kiểm tra trạng thái vé:** Xem vé đã thanh toán hay chưa
- **Tính toán giá vé:** Tự động tính giá dựa trên loại ghế, suất chiếu, khuyến mãi
- **Xem lịch sử đặt vé:** Tra cứu các vé đã được đặt trong hệ thống

### 5. Quản lý Khách Hàng (Customer Management)

- **Đăng ký khách hàng mới:** Tạo tài khoản khách hàng với thông tin cá nhân
- **Cập nhật thông tin khách hàng:** Sửa thông tin như tên, email, số điện thoại
- **Xem lịch sử giao dịch:** Tra cứu các vé đã mua của khách hàng
- **Quản lý điểm thưởng:** Tích điểm và áp dụng ưu đãi cho khách hàng thân thiết
- **Tìm kiếm khách hàng:** Tìm kiếm theo tên, số điện thoại hoặc email

### 6. Báo Cáo và Thống Kê (Reporting)

- **Báo cáo doanh thu:** Thống kê doanh thu theo ngày, tuần, tháng
- **Báo cáo phim phổ biến:** Xem các phim có số lượng vé bán nhiều nhất
- **Báo cáo suất chiếu:** Thống kê tỷ lệ lấp đầy ghế của các suất chiếu
- **Báo cáo khách hàng:** Phân tích hành vi và sở thích của khách hàng

### 7. Xác Thực và Phân Quyền (Authentication & Authorization)

- **Đăng nhập:** Xác thực người dùng (nhân viên, quản lý)
- **Phân quyền:** Giới hạn chức năng theo vai trò (admin, nhân viên bán vé, quản lý)
- **Quản lý tài khoản:** Tạo, sửa, xóa tài khoản nhân viên

### 8. Chức Năng Hỗ Trợ Khác

- **Validation dữ liệu:** Kiểm tra tính hợp lệ của dữ liệu nhập vào
- **Thông báo:** Hiển thị thông báo lỗi, thành công cho người dùng
- **Backup và restore:** Sao lưu và khôi phục dữ liệu database
- **Xuất báo cáo:** Xuất các báo cáo ra file Excel, PDF

## Code Implementation cho từng phần

### 1. Models - Entity Classes (.NET 10.0)

### Movie.cs

```
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace CinemaManagement.Models.Entities
{
    [Table("Movies")]
    public class Movie
    {
        [Key]
        public int MovieId { get; set; }

        [Required]
        [MaxLength(200)]
        public string Title { get; set; } = string.Empty;

        [MaxLength(100)]
        public string Genre { get; set; } = string.Empty;

        public int Duration { get; set; } // Thời lượng tính bằng phút

        [MaxLength(200)]
        public string Director { get; set; } = string.Empty;

        [MaxLength(1000)]
        public string Description { get; set; } = string.Empty;

        public DateTime ReleaseDate { get; set; }

        [MaxLength(500)]
        public string? PosterUrl { get; set; }

        public bool IsActive { get; set; } = true;

        public DateTime CreatedAt { get; set; } = DateTime.Now;

        public DateTime? UpdatedAt { get; set; }

        // Navigation properties
        public virtual ICollection<Showtime> Showtimes { get; set; } = new List<Showtime>();
    }
}
```

### Cinema.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace CinemaManagement.Models.Entities
{
    [Table("Cinemas")]
    public class Cinema
    {
        [Key]
        public int CinemaId { get; set; }

        [Required]
        [MaxLength(200)]
        public string Name { get; set; } = string.Empty;

        [MaxLength(500)]
        public string Address { get; set; } = string.Empty;

        [MaxLength(20)]
        public string PhoneNumber { get; set; } = string.Empty;

        public int TotalRooms { get; set; }

        public bool IsActive { get; set; } = true;

        public DateTime CreatedAt { get; set; } = DateTime.Now;

        // Navigation properties
        public virtual ICollection<CinemaRoom> CinemaRooms { get; set; } = new List<CinemaRoom>();
    }

    [Table("CinemaRooms")]
    public class CinemaRoom
    {
        [Key]
        public int RoomId { get; set; }

        [Required]
        [MaxLength(50)]
        public string RoomName { get; set; } = string.Empty;

        public int CinemaId { get; set; }

        public int TotalSeats { get; set; }

        public bool IsActive { get; set; } = true;

        // Navigation properties
        [ForeignKey("CinemaId")]
        public virtual Cinema Cinema { get; set; } = null!;

        public virtual ICollection<Seat> Seats { get; set; } = new List<Seat>();
        public virtual ICollection<Showtime> Showtimes { get; set; } = new List<Showtime>();
    }

    [Table("Seats")]
    public class Seat
    {
        [Key]
        public int SeatId { get; set; }

        public int RoomId { get; set; }

        [Required]
        [MaxLength(10)]
        public string SeatNumber { get; set; } = string.Empty;

        [Required]
        [MaxLength(20)]
        public string SeatType { get; set; } = "Standard"; // Standard, VIP, Couple

        public decimal Price { get; set; }

        public bool IsActive { get; set; } = true;

        // Navigation properties
        [ForeignKey("RoomId")]
        public virtual CinemaRoom CinemaRoom { get; set; } = null!;
    }
}
```

### Showtime.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace CinemaManagement.Models.Entities
{
    [Table("Showtimes")]
    public class Showtime
    {
        [Key]
        public int ShowtimeId { get; set; }

        public int MovieId { get; set; }

        public int RoomId { get; set; }

        public DateTime ShowDate { get; set; }

        public TimeSpan ShowTime { get; set; }

        public decimal BasePrice { get; set; }

        public bool IsActive { get; set; } = true;

        public DateTime CreatedAt { get; set; } = DateTime.Now;

        // Navigation properties
        [ForeignKey("MovieId")]
        public virtual Movie Movie { get; set; } = null!;

        [ForeignKey("RoomId")]
        public virtual CinemaRoom CinemaRoom { get; set; } = null!;

        public virtual ICollection<Ticket> Tickets { get; set; } = new List<Ticket>();
    }
}
```

### Ticket.cs

```
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace CinemaManagement.Models.Entities
{
    [Table("Tickets")]
    public class Ticket
    {
        [Key]
        public int TicketId { get; set; }

        public int ShowtimeId { get; set; }

        public int CustomerId { get; set; }

        public int SeatId { get; set; }

        public decimal Price { get; set; }

        public DateTime BookingDate { get; set; } = DateTime.Now;

        public bool IsPaid { get; set; } = false;

        public bool IsCancelled { get; set; } = false;

        [MaxLength(50)]
        public string? PaymentMethod { get; set; }

        // Navigation properties
        [ForeignKey("ShowtimeId")]
        public virtual Showtime Showtime { get; set; } = null!;

        [ForeignKey("CustomerId")]
        public virtual Customer Customer { get; set; } = null!;

        [ForeignKey("SeatId")]
        public virtual Seat Seat { get; set; } = null!;
    }
}
```

### Customer.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace CinemaManagement.Models.Entities
{
    [Table("Customers")]
    public class Customer
    {
        [Key]
        public int CustomerId { get; set; }

        [Required]
        [MaxLength(200)]
        public string FullName { get; set; } = string.Empty;

        [MaxLength(100)]
        [EmailAddress]
        public string Email { get; set; } = string.Empty;

        [MaxLength(20)]
        public string PhoneNumber { get; set; } = string.Empty;

        public DateTime? DateOfBirth { get; set; }

        public int LoyaltyPoints { get; set; } = 0;

        public DateTime CreatedAt { get; set; } = DateTime.Now;

        public bool IsActive { get; set; } = true;

        // Navigation properties
        public virtual ICollection<Ticket> Tickets { get; set; } = new List<Ticket>();
    }

    [Table("Users")]
    public class User
    {
        [Key]
        public int UserId { get; set; }

        [Required]
        [MaxLength(100)]
        public string Username { get; set; } = string.Empty;

        [Required]
        [MaxLength(256)]
        public string PasswordHash { get; set; } = string.Empty;

        [Required]
        [MaxLength(200)]
        public string FullName { get; set; } = string.Empty;

        [Required]
        [MaxLength(50)]
        public string Role { get; set; } = "Staff"; // Admin, Manager, Staff

        public bool IsActive { get; set; } = true;

        public DateTime CreatedAt { get; set; } = DateTime.Now;
    }
}
```

### 2. Database Context

### CinemaDbContext.cs

```
using Microsoft.EntityFrameworkCore;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.Models.Database
{
    public class CinemaDbContext : DbContext
    {
        public DbSet<Movie> Movies { get; set; }
        public DbSet<Cinema> Cinemas { get; set; }
        public DbSet<CinemaRoom> CinemaRooms { get; set; }
        public DbSet<Seat> Seats { get; set; }
        public DbSet<Showtime> Showtimes { get; set; }
        public DbSet<Ticket> Tickets { get; set; }
        public DbSet<Customer> Customers { get; set; }
        public DbSet<User> Users { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            if (!optionsBuilder.IsConfigured)
            {
                optionsBuilder.UseSqlServer(
                    @"Server=localhost;Database=CinemaManagementDB;Trusted_Connection=True;TrustServerCertificate=True;");
            }
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);

            // Configure relationships
            modelBuilder.Entity<Movie>()
                .HasMany(m => m.Showtimes)
                .WithOne(s => s.Movie)
                .HasForeignKey(s => s.MovieId)
                .OnDelete(DeleteBehavior.Restrict);

            modelBuilder.Entity<CinemaRoom>()
                .HasOne(r => r.Cinema)
                .WithMany(c => c.CinemaRooms)
                .HasForeignKey(r => r.CinemaId)
                .OnDelete(DeleteBehavior.Cascade);

            modelBuilder.Entity<Seat>()
                .HasOne(s => s.CinemaRoom)
                .WithMany(r => r.Seats)
                .HasForeignKey(s => s.RoomId)
                .OnDelete(DeleteBehavior.Cascade);

            modelBuilder.Entity<Showtime>()
                .HasOne(s => s.CinemaRoom)
                .WithMany(r => r.Showtimes)
                .HasForeignKey(s => s.RoomId)
                .OnDelete(DeleteBehavior.Restrict);

            modelBuilder.Entity<Ticket>()
                .HasOne(t => t.Showtime)
                .WithMany(s => s.Tickets)
                .HasForeignKey(t => t.ShowtimeId)
                .OnDelete(DeleteBehavior.Restrict);

            modelBuilder.Entity<Ticket>()
                .HasOne(t => t.Customer)
                .WithMany(c => c.Tickets)
                .HasForeignKey(t => t.CustomerId)
                .OnDelete(DeleteBehavior.Restrict);

            // Configure decimal precision
            modelBuilder.Entity<Seat>()
                .Property(s => s.Price)
                .HasPrecision(18, 2);

            modelBuilder.Entity<Showtime>()
                .Property(s => s.BasePrice)
                .HasPrecision(18, 2);

            modelBuilder.Entity<Ticket>()
                .Property(t => t.Price)
                .HasPrecision(18, 2);
        }
    }
}
```

### 3. Helpers - MVVM Base Classes

### ObservableObject.cs

```
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace CinemaManagement.Helpers
{
    public class ObservableObject : INotifyPropertyChanged
    {
        public event PropertyChangedEventHandler? PropertyChanged;

        protected virtual void OnPropertyChanged([CallerMemberName] string? propertyName = null)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }

        protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string? propertyName = null)
        {
            if (EqualityComparer<T>.Default.Equals(field, value))
                return false;

            field = value;
            OnPropertyChanged(propertyName);
            return true;
        }
    }
}
```

### CommandBase.cs

```
using System;
using System.Windows.Input;

namespace CinemaManagement.Helpers
{
    public class RelayCommand : ICommand
    {
        private readonly Action<object?> _execute;
        private readonly Func<object?, bool>? _canExecute;

        public RelayCommand(Action<object?> execute, Func<object?, bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public event EventHandler? CanExecuteChanged
        {
            add { CommandManager.RequerySuggested += value; }
            remove { CommandManager.RequerySuggested -= value; }
        }

        public bool CanExecute(object? parameter)
        {
            return _canExecute == null || _canExecute(parameter);
        }

        public void Execute(object? parameter)
        {
            _execute(parameter);
        }
    }

    // For WinForms compatibility
    public class CommandBase : ICommand
    {
        private readonly Action _execute;
        private readonly Func<bool>? _canExecute;

        public CommandBase(Action execute, Func<bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public event EventHandler? CanExecuteChanged;

        public bool CanExecute(object? parameter)
        {
            return _canExecute == null || _canExecute();
        }

        public void Execute(object? parameter)
        {
            _execute();
        }

        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged?.Invoke(this, EventArgs.Empty);
        }
    }
}
```

### CommandBase.cs (Không sử dụng CommandManager)

```
using System;
using System.Windows.Input;

namespace CinemaManagement.Helpers
{
    public class RelayCommand : ICommand
    {
        private readonly Action<object?> _execute;
        private readonly Func<object?, bool>? _canExecute;

        public RelayCommand(Action<object?> execute, Func<object?, bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public event EventHandler? CanExecuteChanged;

        public bool CanExecute(object? parameter)
        {
            return _canExecute == null || _canExecute(parameter);
        }

        public void Execute(object? parameter)
        {
            _execute(parameter);
        }

        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged?.Invoke(this, EventArgs.Empty);
        }
    }

    // Command cho WinForms - Không sử dụng CommandManager
    public class CommandBase : ICommand
    {
        private readonly Action _execute;
        private readonly Func<bool>? _canExecute;

        public CommandBase(Action execute, Func<bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public event EventHandler? CanExecuteChanged;

        public bool CanExecute(object? parameter)
        {
            return _canExecute == null || _canExecute();
        }

        public void Execute(object? parameter)
        {
            _execute();
        }

        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged?.Invoke(this, EventArgs.Empty);
        }
    }

    // Command với tham số - Không sử dụng CommandManager
    public class ParameterCommand : ICommand
    {
        private readonly Action<object?> _execute;
        private readonly Func<object?, bool>? _canExecute;

        public ParameterCommand(Action<object?> execute, Func<object?, bool>? canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute));
            _canExecute = canExecute;
        }

        public event EventHandler? CanExecuteChanged;

        public bool CanExecute(object? parameter)
        {
            return _canExecute == null || _canExecute(parameter);
        }

        public void Execute(object? parameter)
        {
            _execute(parameter);
        }

        public void RaiseCanExecuteChanged()
        {
            CanExecuteChanged?.Invoke(this, EventArgs.Empty);
        }
    }
}
```

### DialogHelper.cs

```
using System;
using System.Windows.Forms;

namespace CinemaManagement.Helpers
{
    public static class DialogHelper
    {
        public static void ShowError(string message, string title = "Lỗi")
        {
            MessageBox.Show(message, title, MessageBoxButtons.OK, MessageBoxIcon.Error);
        }

        public static void ShowSuccess(string message, string title = "Thành công")
        {
            MessageBox.Show(message, title, MessageBoxButtons.OK, MessageBoxIcon.Information);
        }

        public static void ShowWarning(string message, string title = "Cảnh báo")
        {
            MessageBox.Show(message, title, MessageBoxButtons.OK, MessageBoxIcon.Warning);
        }

        public static bool ShowConfirmation(string message, string title = "Xác nhận")
        {
            var result = MessageBox.Show(message, title, MessageBoxButtons.YesNo, MessageBoxIcon.Question);
            return result == DialogResult.Yes;
        }

        public static void ShowInfo(string message, string title = "Thông tin")
        {
            MessageBox.Show(message, title, MessageBoxButtons.OK, MessageBoxIcon.Information);
        }
    }
}
```

### 4. ViewModels - Base ViewModel

### BaseViewModel.cs

```
using System;
using CinemaManagement.Helpers;
using CinemaManagement.Models.Database;

namespace CinemaManagement.ViewModels
{
    public abstract class BaseViewModel : ObservableObject, IDisposable
    {
        protected readonly CinemaDbContext _context;
        private bool _isBusy;

        public bool IsBusy
        {
            get => _isBusy;
            set => SetProperty(ref _isBusy, value);
        }

        protected BaseViewModel()
        {
            _context = new CinemaDbContext();
        }

        protected void ShowError(string message)
        {
            DialogHelper.ShowError(message);
        }

        protected void ShowSuccess(string message)
        {
            DialogHelper.ShowSuccess(message);
        }

        protected bool ShowConfirmation(string message)
        {
            return DialogHelper.ShowConfirmation(message);
        }

        public virtual void Dispose()
        {
            _context?.Dispose();
        }
    }
}
```

### 5. Features - Movie Management

### MovieRepository.cs

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using CinemaManagement.Models.Database;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.Features.MovieManagement
{
    public class MovieRepository
    {
        private readonly CinemaDbContext _context;

        public MovieRepository(CinemaDbContext context)
        {
            _context = context;
        }

        public List<Movie> GetAllMovies()
        {
            return _context.Movies
                .Where(m => m.IsActive)
                .OrderByDescending(m => m.CreatedAt)
                .ToList();
        }

        public Movie? GetMovieById(int id)
        {
            return _context.Movies.Find(id);
        }

        public List<Movie> SearchMovies(string keyword)
        {
            return _context.Movies
                .Where(m => m.IsActive && 
                       (m.Title.Contains(keyword) || 
                        m.Genre.Contains(keyword) || 
                        m.Director.Contains(keyword)))
                .ToList();
        }

        public void AddMovie(Movie movie)
        {
            movie.CreatedAt = DateTime.Now;
            _context.Movies.Add(movie);
            _context.SaveChanges();
        }

        public void UpdateMovie(Movie movie)
        {
            movie.UpdatedAt = DateTime.Now;
            _context.Movies.Update(movie);
            _context.SaveChanges();
        }

        public void DeleteMovie(int id)
        {
            var movie = _context.Movies.Find(id);
            if (movie != null)
            {
                movie.IsActive = false;
                movie.UpdatedAt = DateTime.Now;
                _context.SaveChanges();
            }
        }

        public bool IsMovieExist(string title, int? excludeId = null)
        {
            return _context.Movies.Any(m => 
                m.Title == title && 
                m.IsActive && 
                (!excludeId.HasValue || m.MovieId != excludeId.Value));
        }
    }
}
```

### MovieService.cs

```
using System;
using System.Collections.Generic;
using CinemaManagement.Models.Database;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.Features.MovieManagement
{
    public class MovieService
    {
        private readonly MovieRepository _repository;

        public MovieService(CinemaDbContext context)
        {
            _repository = new MovieRepository(context);
        }

        public List<Movie> GetAllMovies()
        {
            return _repository.GetAllMovies();
        }

        public Movie? GetMovieById(int id)
        {
            return _repository.GetMovieById(id);
        }

        public List<Movie> SearchMovies(string keyword)
        {
            if (string.IsNullOrWhiteSpace(keyword))
                return GetAllMovies();

            return _repository.SearchMovies(keyword.Trim());
        }

        public (bool Success, string Message) AddMovie(Movie movie)
        {
            try
            {
                if (string.IsNullOrWhiteSpace(movie.Title))
                    return (false, "Tên phim không được để trống");

                if (movie.Duration <= 0)
                    return (false, "Thời lượng phim phải lớn hơn 0");

                if (_repository.IsMovieExist(movie.Title))
                    return (false, "Phim này đã tồn tại trong hệ thống");

                _repository.AddMovie(movie);
                return (true, "Thêm phim thành công");
            }
            catch (Exception ex)
            {
                return (false, $"Lỗi khi thêm phim: {ex.Message}");
            }
        }

        public (bool Success, string Message) UpdateMovie(Movie movie)
        {
            try
            {
                if (string.IsNullOrWhiteSpace(movie.Title))
                    return (false, "Tên phim không được để trống");

                if (movie.Duration <= 0)
                    return (false, "Thời lượng phim phải lớn hơn 0");

                if (_repository.IsMovieExist(movie.Title, movie.MovieId))
                    return (false, "Tên phim này đã được sử dụng");

                _repository.UpdateMovie(movie);
                return (true, "Cập nhật phim thành công");
            }
            catch (Exception ex)
            {
                return (false, $"Lỗi khi cập nhật phim: {ex.Message}");
            }
        }

        public (bool Success, string Message) DeleteMovie(int id)
        {
            try
            {
                var movie = _repository.GetMovieById(id);
                if (movie == null)
                    return (false, "Không tìm thấy phim");

                _repository.DeleteMovie(id);
                return (true, "Xóa phim thành công");
            }
            catch (Exception ex)
            {
                return (false, $"Lỗi khi xóa phim: {ex.Message}");
            }
        }
    }
}
```

### MovieManagementViewModel.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;
using System.Windows.Input;
using CinemaManagement.Helpers;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.ViewModels
{
    public class MovieManagementViewModel : BaseViewModel
    {
        private readonly Features.MovieManagement.MovieService _movieService;
        private BindingList<Movie> _movies;
        private Movie? _selectedMovie;
        private string _searchKeyword = string.Empty;

        public BindingList<Movie> Movies
        {
            get => _movies;
            set => SetProperty(ref _movies, value);
        }

        public Movie? SelectedMovie
        {
            get => _selectedMovie;
            set => SetProperty(ref _selectedMovie, value);
        }

        public string SearchKeyword
        {
            get => _searchKeyword;
            set => SetProperty(ref _searchKeyword, value);
        }

        public ICommand LoadMoviesCommand { get; }
        public ICommand AddMovieCommand { get; }
        public ICommand UpdateMovieCommand { get; }
        public ICommand DeleteMovieCommand { get; }
        public ICommand SearchMoviesCommand { get; }
        public ICommand ClearFormCommand { get; }

        public MovieManagementViewModel()
        {
            _movieService = new Features.MovieManagement.MovieService(_context);
            _movies = new BindingList<Movie>();

            LoadMoviesCommand = new CommandBase(LoadMovies);
            AddMovieCommand = new CommandBase(AddMovie, CanAddMovie);
            UpdateMovieCommand = new CommandBase(UpdateMovie, CanUpdateMovie);
            DeleteMovieCommand = new CommandBase(DeleteMovie, CanDeleteMovie);
            SearchMoviesCommand = new CommandBase(SearchMovies);
            ClearFormCommand = new CommandBase(ClearForm);

            LoadMovies();
        }

        private void LoadMovies()
        {
            try
            {
                IsBusy = true;
                var movies = _movieService.GetAllMovies();
                Movies = new BindingList<Movie>(movies);
            }
            catch (Exception ex)
            {
                ShowError($"Lỗi khi tải danh sách phim: {ex.Message}");
            }
            finally
            {
                IsBusy = false;
            }
        }

        private bool CanAddMovie()
        {
            return SelectedMovie != null && !IsBusy;
        }

        private void AddMovie()
        {
            if (SelectedMovie == null) return;

            var result = _movieService.AddMovie(SelectedMovie);
            if (result.Success)
            {
                ShowSuccess(result.Message);
                LoadMovies();
                ClearForm();
            }
            else
            {
                ShowError(result.Message);
            }
        }

        private bool CanUpdateMovie()
        {
            return SelectedMovie != null && SelectedMovie.MovieId > 0 && !IsBusy;
        }

        private void UpdateMovie()
        {
            if (SelectedMovie == null) return;

            var result = _movieService.UpdateMovie(SelectedMovie);
            if (result.Success)
            {
                ShowSuccess(result.Message);
                LoadMovies();
            }
            else
            {
                ShowError(result.Message);
            }
        }

        private bool CanDeleteMovie()
        {
            return SelectedMovie != null && SelectedMovie.MovieId > 0 && !IsBusy;
        }

        private void DeleteMovie()
        {
            if (SelectedMovie == null) return;

            if (!ShowConfirmation($"Bạn có chắc muốn xóa phim '{SelectedMovie.Title}'?"))
                return;

            var result = _movieService.DeleteMovie(SelectedMovie.MovieId);
            if (result.Success)
            {
                ShowSuccess(result.Message);
                LoadMovies();
                ClearForm();
            }
            else
            {
                ShowError(result.Message);
            }
        }

        private void SearchMovies()
        {
            try
            {
                IsBusy = true;
                var movies = _movieService.SearchMovies(SearchKeyword);
                Movies = new BindingList<Movie>(movies);
            }
            catch (Exception ex)
            {
                ShowError($"Lỗi khi tìm kiếm: {ex.Message}");
            }
            finally
            {
                IsBusy = false;
            }
        }

        private void ClearForm()
        {
            SelectedMovie = new Movie
            {
                ReleaseDate = DateTime.Now
            };
            SearchKeyword = string.Empty;
        }
    }
}
```

### 6. Views - MovieManagementForm

### MovieManagementForm.cs

```
using System;
using System.Windows.Forms;
using CinemaManagement.ViewModels;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.Views
{
    public partial class MovieManagementForm : Form
    {
        private readonly MovieManagementViewModel _viewModel;

        public MovieManagementForm()
        {
            InitializeComponent();
            _viewModel = new MovieManagementViewModel();
            SetupBindings();
            InitializeForm();
        }

        private void InitializeForm()
        {
            this.Text = "Quản lý Phim";
            this.StartPosition = FormStartPosition.CenterScreen;
            this.FormBorderStyle = FormBorderStyle.FixedDialog;
            this.MaximizeBox = false;
        }

        private void SetupBindings()
        {
            // Binding DataGridView
            dgvMovies.DataSource = _viewModel.Movies;
            dgvMovies.SelectionChanged += DgvMovies_SelectionChanged;

            // Setup event handlers
            btnAdd.Click += BtnAdd_Click;
            btnUpdate.Click += BtnUpdate_Click;
            btnDelete.Click += BtnDelete_Click;
            btnSearch.Click += BtnSearch_Click;
            btnClear.Click += BtnClear_Click;
            btnRefresh.Click += BtnRefresh_Click;

            // Binding textbox search
            txtSearch.TextChanged += (s, e) => _viewModel.SearchKeyword = txtSearch.Text;
        }

        private void DgvMovies_SelectionChanged(object? sender, EventArgs e)
        {
            if (dgvMovies.CurrentRow?.DataBoundItem is Movie selectedMovie)
            {
                txtTitle.Text = selectedMovie.Title;
                txtGenre.Text = selectedMovie.Genre;
                txtDuration.Text = selectedMovie.Duration.ToString();
                txtDirector.Text = selectedMovie.Director;
                txtDescription.Text = selectedMovie.Description;
                dtpReleaseDate.Value = selectedMovie.ReleaseDate;
                txtPosterUrl.Text = selectedMovie.PosterUrl ?? string.Empty;

                _viewModel.SelectedMovie = selectedMovie;
            }
        }

        private void BtnAdd_Click(object? sender, EventArgs e)
        {
            var movie = new Movie
            {
                Title = txtTitle.Text.Trim(),
                Genre = txtGenre.Text.Trim(),
                Duration = int.TryParse(txtDuration.Text, out int duration) ? duration : 0,
                Director = txtDirector.Text.Trim(),
                Description = txtDescription.Text.Trim(),
                ReleaseDate = dtpReleaseDate.Value,
                PosterUrl = txtPosterUrl.Text.Trim()
            };

            _viewModel.SelectedMovie = movie;
            _viewModel.AddMovieCommand.Execute(null);
        }

        private void BtnUpdate_Click(object? sender, EventArgs e)
        {
            if (_viewModel.SelectedMovie == null)
            {
                MessageBox.Show("Vui lòng chọn phim cần cập nhật", "Thông báo", 
                    MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _viewModel.SelectedMovie.Title = txtTitle.Text.Trim();
            _viewModel.SelectedMovie.Genre = txtGenre.Text.Trim();
            _viewModel.SelectedMovie.Duration = int.TryParse(txtDuration.Text, out int duration) ? duration : 0;
            _viewModel.SelectedMovie.Director = txtDirector.Text.Trim();
            _viewModel.SelectedMovie.Description = txtDescription.Text.Trim();
            _viewModel.SelectedMovie.ReleaseDate = dtpReleaseDate.Value;
            _viewModel.SelectedMovie.PosterUrl = txtPosterUrl.Text.Trim();

            _viewModel.UpdateMovieCommand.Execute(null);
        }

        private void BtnDelete_Click(object? sender, EventArgs e)
        {
            if (_viewModel.SelectedMovie == null)
            {
                MessageBox.Show("Vui lòng chọn phim cần xóa", "Thông báo", 
                    MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _viewModel.DeleteMovieCommand.Execute(null);
        }

        private void BtnSearch_Click(object? sender, EventArgs e)
        {
            _viewModel.SearchMoviesCommand.Execute(null);
        }

        private void BtnClear_Click(object? sender, EventArgs e)
        {
            ClearInputFields();
            _viewModel.ClearFormCommand.Execute(null);
        }

        private void BtnRefresh_Click(object? sender, EventArgs e)
        {
            _viewModel.LoadMoviesCommand.Execute(null);
        }

        private void ClearInputFields()
        {
            txtTitle.Clear();
            txtGenre.Clear();
            txtDuration.Clear();
            txtDirector.Clear();
            txtDescription.Clear();
            txtPosterUrl.Clear();
            dtpReleaseDate.Value = DateTime.Now;
            txtSearch.Clear();
        }

        protected override void OnFormClosing(FormClosingEventArgs e)
        {
            _viewModel?.Dispose();
            base.OnFormClosing(e);
        }
    }
}
```

### MovieManagementForm.Designer.cs

```
namespace CinemaManagement.Views
{
    partial class MovieManagementForm
    {
        private System.ComponentModel.IContainer components = null;
        private System.Windows.Forms.GroupBox groupBoxInfo;
        private System.Windows.Forms.GroupBox groupBoxList;
        private System.Windows.Forms.DataGridView dgvMovies;
        private System.Windows.Forms.TextBox txtTitle;
        private System.Windows.Forms.TextBox txtGenre;
        private System.Windows.Forms.TextBox txtDuration;
        private System.Windows.Forms.TextBox txtDirector;
        private System.Windows.Forms.TextBox txtDescription;
        private System.Windows.Forms.TextBox txtPosterUrl;
        private System.Windows.Forms.TextBox txtSearch;
        private System.Windows.Forms.DateTimePicker dtpReleaseDate;
        private System.Windows.Forms.Button btnAdd;
        private System.Windows.Forms.Button btnUpdate;
        private System.Windows.Forms.Button btnDelete;
        private System.Windows.Forms.Button btnSearch;
        private System.Windows.Forms.Button btnClear;
        private System.Windows.Forms.Button btnRefresh;
        private System.Windows.Forms.Label lblTitle;
        private System.Windows.Forms.Label lblGenre;
        private System.Windows.Forms.Label lblDuration;
        private System.Windows.Forms.Label lblDirector;
        private System.Windows.Forms.Label lblDescription;
        private System.Windows.Forms.Label lblReleaseDate;
        private System.Windows.Forms.Label lblPosterUrl;
        private System.Windows.Forms.Label lblSearch;

        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        private void InitializeComponent()
        {
            this.groupBoxInfo = new System.Windows.Forms.GroupBox();
            this.groupBoxList = new System.Windows.Forms.GroupBox();
            this.dgvMovies = new System.Windows.Forms.DataGridView();
            this.txtTitle = new System.Windows.Forms.TextBox();
            this.txtGenre = new System.Windows.Forms.TextBox();
            this.txtDuration = new System.Windows.Forms.TextBox();
            this.txtDirector = new System.Windows.Forms.TextBox();
            this.txtDescription = new System.Windows.Forms.TextBox();
            this.txtPosterUrl = new System.Windows.Forms.TextBox();
            this.txtSearch = new System.Windows.Forms.TextBox();
            this.dtpReleaseDate = new System.Windows.Forms.DateTimePicker();
            this.btnAdd = new System.Windows.Forms.Button();
            this.btnUpdate = new System.Windows.Forms.Button();
            this.btnDelete = new System.Windows.Forms.Button();
            this.btnSearch = new System.Windows.Forms.Button();
            this.btnClear = new System.Windows.Forms.Button();
            this.btnRefresh = new System.Windows.Forms.Button();
            this.lblTitle = new System.Windows.Forms.Label();
            this.lblGenre = new System.Windows.Forms.Label();
            this.lblDuration = new System.Windows.Forms.Label();
            this.lblDirector = new System.Windows.Forms.Label();
            this.lblDescription = new System.Windows.Forms.Label();
            this.lblReleaseDate = new System.Windows.Forms.Label();
            this.lblPosterUrl = new System.Windows.Forms.Label();
            this.lblSearch = new System.Windows.Forms.Label();

            this.groupBoxInfo.SuspendLayout();
            this.groupBoxList.SuspendLayout();
            ((System.ComponentModel.ISupportInitialize)(this.dgvMovies)).BeginInit();
            this.SuspendLayout();

            // groupBoxList
            this.groupBoxList.Controls.Add(this.lblSearch);
            this.groupBoxList.Controls.Add(this.txtSearch);
            this.groupBoxList.Controls.Add(this.btnSearch);
            this.groupBoxList.Controls.Add(this.btnRefresh);
            this.groupBoxList.Controls.Add(this.dgvMovies);
            this.groupBoxList.Location = new System.Drawing.Point(12, 12);
            this.groupBoxList.Name = "groupBoxList";
            this.groupBoxList.Size = new System.Drawing.Size(780, 380);
            this.groupBoxList.TabIndex = 0;
            this.groupBoxList.TabStop = false;
            this.groupBoxList.Text = "Danh sách phim";

            // lblSearch
            this.lblSearch.AutoSize = true;
            this.lblSearch.Location = new System.Drawing.Point(20, 25);
            this.lblSearch.Name = "lblSearch";
            this.lblSearch.Size = new System.Drawing.Size(56, 13);
            this.lblSearch.TabIndex = 0;
            this.lblSearch.Text = "Tìm kiếm:";

            // txtSearch
            this.txtSearch.Location = new System.Drawing.Point(100, 22);
            this.txtSearch.Name = "txtSearch";
            this.txtSearch.Size = new System.Drawing.Size(400, 20);
            this.txtSearch.TabIndex = 1;

            // btnSearch
            this.btnSearch.Location = new System.Drawing.Point(520, 20);
            this.btnSearch.Name = "btnSearch";
            this.btnSearch.Size = new System.Drawing.Size(90, 25);
            this.btnSearch.TabIndex = 2;
            this.btnSearch.Text = "Tìm kiếm";
            this.btnSearch.UseVisualStyleBackColor = true;

            // btnRefresh
            this.btnRefresh.Location = new System.Drawing.Point(620, 20);
            this.btnRefresh.Name = "btnRefresh";
            this.btnRefresh.Size = new System.Drawing.Size(90, 25);
            this.btnRefresh.TabIndex = 3;
            this.btnRefresh.Text = "Tải lại";
            this.btnRefresh.UseVisualStyleBackColor = true;

            // dgvMovies
            this.dgvMovies.AllowUserToAddRows = false;
            this.dgvMovies.AllowUserToDeleteRows = false;
            this.dgvMovies.AutoSizeColumnsMode = System.Windows.Forms.DataGridViewAutoSizeColumnsMode.Fill;
            this.dgvMovies.ColumnHeadersHeightSizeMode = System.Windows.Forms.DataGridViewColumnHeadersHeightSizeMode.AutoSize;
            this.dgvMovies.Location = new System.Drawing.Point(20, 55);
            this.dgvMovies.MultiSelect = false;
            this.dgvMovies.Name = "dgvMovies";
            this.dgvMovies.ReadOnly = true;
            this.dgvMovies.SelectionMode = System.Windows.Forms.DataGridViewSelectionMode.FullRowSelect;
            this.dgvMovies.Size = new System.Drawing.Size(740, 310);
            this.dgvMovies.TabIndex = 4;

            // groupBoxInfo
            this.groupBoxInfo.Controls.Add(this.lblTitle);
            this.groupBoxInfo.Controls.Add(this.txtTitle);
            this.groupBoxInfo.Controls.Add(this.lblGenre);
            this.groupBoxInfo.Controls.Add(this.txtGenre);
            this.groupBoxInfo.Controls.Add(this.lblDuration);
            this.groupBoxInfo.Controls.Add(this.txtDuration);
            this.groupBoxInfo.Controls.Add(this.lblDirector);
            this.groupBoxInfo.Controls.Add(this.txtDirector);
            this.groupBoxInfo.Controls.Add(this.lblDescription);
            this.groupBoxInfo.Controls.Add(this.txtDescription);
            this.groupBoxInfo.Controls.Add(this.lblReleaseDate);
            this.groupBoxInfo.Controls.Add(this.dtpReleaseDate);
            this.groupBoxInfo.Controls.Add(this.lblPosterUrl);
            this.groupBoxInfo.Controls.Add(this.txtPosterUrl);
            this.groupBoxInfo.Controls.Add(this.btnAdd);
            this.groupBoxInfo.Controls.Add(this.btnUpdate);
            this.groupBoxInfo.Controls.Add(this.btnDelete);
            this.groupBoxInfo.Controls.Add(this.btnClear);
            this.groupBoxInfo.Location = new System.Drawing.Point(12, 398);
            this.groupBoxInfo.Name = "groupBoxInfo";
            this.groupBoxInfo.Size = new System.Drawing.Size(780, 280);
            this.groupBoxInfo.TabIndex = 1;
            this.groupBoxInfo.TabStop = false;
            this.groupBoxInfo.Text = "Thông tin phim";

            // lblTitle
            this.lblTitle.AutoSize = true;
            this.lblTitle.Location = new System.Drawing.Point(20, 30);
            this.lblTitle.Name = "lblTitle";
            this.lblTitle.Size = new System.Drawing.Size(58, 13);
            this.lblTitle.TabIndex = 0;
            this.lblTitle.Text = "Tên phim:";

            // txtTitle
            this.txtTitle.Location = new System.Drawing.Point(120, 27);
            this.txtTitle.Name = "txtTitle";
            this.txtTitle.Size = new System.Drawing.Size(300, 20);
            this.txtTitle.TabIndex = 1;

            // lblGenre
            this.lblGenre.AutoSize = true;
            this.lblGenre.Location = new System.Drawing.Point(20, 60);
            this.lblGenre.Name = "lblGenre";
            this.lblGenre.Size = new System.Drawing.Size(51, 13);
            this.lblGenre.TabIndex = 2;
            this.lblGenre.Text = "Thể loại:";

            // txtGenre
            this.txtGenre.Location = new System.Drawing.Point(120, 57);
            this.txtGenre.Name = "txtGenre";
            this.txtGenre.Size = new System.Drawing.Size(300, 20);
            this.txtGenre.TabIndex = 3;

            // lblDuration
            this.lblDuration.AutoSize = true;
            this.lblDuration.Location = new System.Drawing.Point(20, 90);
            this.lblDuration.Name = "lblDuration";
            this.lblDuration.Size = new System.Drawing.Size(93, 13);
            this.lblDuration.TabIndex = 4;
            this.lblDuration.Text = "Thời lượng (phút):";

            // txtDuration
            this.txtDuration.Location = new System.Drawing.Point(120, 87);
            this.txtDuration.Name = "txtDuration";
            this.txtDuration.Size = new System.Drawing.Size(150, 20);
            this.txtDuration.TabIndex = 5;

            // lblDirector
            this.lblDirector.AutoSize = true;
            this.lblDirector.Location = new System.Drawing.Point(450, 30);
            this.lblDirector.Name = "lblDirector";
            this.lblDirector.Size = new System.Drawing.Size(58, 13);
            this.lblDirector.TabIndex = 6;
            this.lblDirector.Text = "Đạo diễn:";

            // txtDirector
            this.txtDirector.Location = new System.Drawing.Point(540, 27);
            this.txtDirector.Name = "txtDirector";
            this.txtDirector.Size = new System.Drawing.Size(220, 20);
            this.txtDirector.TabIndex = 7;

            // lblReleaseDate
            this.lblReleaseDate.AutoSize = true;
            this.lblReleaseDate.Location = new System.Drawing.Point(450, 60);
            this.lblReleaseDate.Name = "lblReleaseDate";
            this.lblReleaseDate.Size = new System.Drawing.Size(82, 13);
            this.lblReleaseDate.TabIndex = 8;
            this.lblReleaseDate.Text = "Ngày phát hành:";

            // dtpReleaseDate
            this.dtpReleaseDate.Format = System.Windows.Forms.DateTimePickerFormat.Short;
            this.dtpReleaseDate.Location = new System.Drawing.Point(540, 57);
            this.dtpReleaseDate.Name = "dtpReleaseDate";
            this.dtpReleaseDate.Size = new System.Drawing.Size(220, 20);
            this.dtpReleaseDate.TabIndex = 9;

            // lblPosterUrl
            this.lblPosterUrl.AutoSize = true;
            this.lblPosterUrl.Location = new System.Drawing.Point(450, 90);
            this.lblPosterUrl.Name = "lblPosterUrl";
            this.lblPosterUrl.Size = new System.Drawing.Size(78, 13);
            this.lblPosterUrl.TabIndex = 10;
            this.lblPosterUrl.Text = "URL Poster:";

            // txtPosterUrl
            this.txtPosterUrl.Location = new System.Drawing.Point(540, 87);
            this.txtPosterUrl.Name = "txtPosterUrl";
            this.txtPosterUrl.Size = new System.Drawing.Size(220, 20);
            this.txtPosterUrl.TabIndex = 11;

            // lblDescription
            this.lblDescription.AutoSize = true;
            this.lblDescription.Location = new System.Drawing.Point(20, 120);
            this.lblDescription.Name = "lblDescription";
            this.lblDescription.Size = new System.Drawing.Size(42, 13);
            this.lblDescription.TabIndex = 12;
            this.lblDescription.Text = "Mô tả:";

            // txtDescription
            this.txtDescription.Location = new System.Drawing.Point(120, 117);
            this.txtDescription.Multiline = true;
            this.txtDescription.Name = "txtDescription";
            this.txtDescription.ScrollBars = System.Windows.Forms.ScrollBars.Vertical;
            this.txtDescription.Size = new System.Drawing.Size(640, 90);
            this.txtDescription.TabIndex = 13;

            // btnAdd
            this.btnAdd.Location = new System.Drawing.Point(120, 230);
            this.btnAdd.Name = "btnAdd";
            this.btnAdd.Size = new System.Drawing.Size(100, 30);
            this.btnAdd.TabIndex = 14;
            this.btnAdd.Text = "Thêm mới";
            this.btnAdd.UseVisualStyleBackColor = true;

            // btnUpdate
            this.btnUpdate.Location = new System.Drawing.Point(240, 230);
            this.btnUpdate.Name = "btnUpdate";
            this.btnUpdate.Size = new System.Drawing.Size(100, 30);
            this.btnUpdate.TabIndex = 15;
            this.btnUpdate.Text = "Cập nhật";
            this.btnUpdate.UseVisualStyleBackColor = true;

            // btnDelete
            this.btnDelete.Location = new System.Drawing.Point(360, 230);
            this.btnDelete.Name = "btnDelete";
            this.btnDelete.Size = new System.Drawing.Size(100, 30);
            this.btnDelete.TabIndex = 16;
            this.btnDelete.Text = "Xóa";
            this.btnDelete.UseVisualStyleBackColor = true;

            // btnClear
            this.btnClear.Location = new System.Drawing.Point(480, 230);
            this.btnClear.Name = "btnClear";
            this.btnClear.Size = new System.Drawing.Size(100, 30);
            this.btnClear.TabIndex = 17;
            this.btnClear.Text = "Làm mới";
            this.btnClear.UseVisualStyleBackColor = true;

            // MovieManagementForm
            this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(804, 690);
            this.Controls.Add(this.groupBoxList);
            this.Controls.Add(this.groupBoxInfo);
            this.Name = "MovieManagementForm";
            this.Text = "Quản lý Phim";
            this.groupBoxInfo.ResumeLayout(false);
            this.groupBoxInfo.PerformLayout();
            this.groupBoxList.ResumeLayout(false);
            this.groupBoxList.PerformLayout();
            ((System.ComponentModel.ISupportInitialize)(this.dgvMovies)).EndInit();
            this.ResumeLayout(false);
        }
    }
}
```

### 7. App.config - Cấu hình Database

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <connectionStrings>
        <add name="CinemaManagementDB" 
             connectionString="Server=localhost;Database=CinemaManagementDB;Trusted_Connection=True;TrustServerCertificate=True;" 
             providerName="System.Data.SqlClient" />
    </connectionStrings>
</configuration>
```

### 8. Program.cs - Entry Point

```
using System;
using System.Windows.Forms;
using CinemaManagement.Views;

namespace CinemaManagement
{
    internal static class Program
    {
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new MovieManagementForm());
        }
    }
}
```

### 9. Packages cần thiết (.csproj)

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="9.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="9.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="9.0.0">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
  </ItemGroup>

</Project>
```

### 10. Hướng dẫn Migration Database

Chạy các lệnh sau trong Package Manager Console:

```powershell
# Tạo migration đầu tiên
Add-Migration InitialCreate

# Cập nhật database
Update-Database

# Nếu cần rollback
Update-Database -Migration 0

# Tạo migration mới khi có thay đổi
Add-Migration TenMigration

# Xem danh sách migrations
Get-Migration

```

### 8. SQL Script - Tạo Database

```sql
-- Tạo Database
CREATE DATABASE CinemaManagementDB;
GO

USE CinemaManagementDB;
GO

-- Bảng Movies
CREATE TABLE Movies (
    MovieId INT PRIMARY KEY IDENTITY(1,1),
    Title NVARCHAR(200) NOT NULL,
    Genre NVARCHAR(100),
    Duration INT NOT NULL,
    Director NVARCHAR(100),
    Description NVARCHAR(1000),
    ReleaseDate DATETIME NOT NULL,
    PosterUrl NVARCHAR(500),
    IsActive BIT DEFAULT 1,
    CreatedAt DATETIME DEFAULT GETDATE()
);

-- Bảng Cinemas
CREATE TABLE Cinemas (
    CinemaId INT PRIMARY KEY IDENTITY(1,1),
    Name NVARCHAR(200) NOT NULL,
    Address NVARCHAR(500),
    PhoneNumber NVARCHAR(20),
    TotalRooms INT,
    IsActive BIT DEFAULT 1
);

-- Bảng Rooms
CREATE TABLE Rooms (
    RoomId INT PRIMARY KEY IDENTITY(1,1),
    RoomNumber NVARCHAR(50) NOT NULL,
    CinemaId INT NOT NULL,
    TotalSeats INT NOT NULL,
    IsActive BIT DEFAULT 1,
    FOREIGN KEY (CinemaId) REFERENCES Cinemas(CinemaId)
);

-- Bảng Customers
CREATE TABLE Customers (
    CustomerId INT PRIMARY KEY IDENTITY(1,1),
    FullName NVARCHAR(100) NOT NULL,
    Email NVARCHAR(100),
    PhoneNumber NVARCHAR(20),
    DateOfBirth DATETIME,
    LoyaltyPoints INT DEFAULT 0,
    RegisterDate DATETIME DEFAULT GETDATE(),
    IsActive BIT DEFAULT 1
);

-- Bảng Showtimes
CREATE TABLE Showtimes (
    ShowtimeId INT PRIMARY KEY IDENTITY(1,1),
    MovieId INT NOT NULL,
    RoomId INT NOT NULL,
    ShowDate DATE NOT NULL,
    ShowTime TIME NOT NULL,
    BasePrice DECIMAL(18,2) NOT NULL,
    AvailableSeats INT NOT NULL,
    IsActive BIT DEFAULT 1,
    FOREIGN KEY (MovieId) REFERENCES Movies(MovieId),
    FOREIGN KEY (RoomId) REFERENCES Rooms(RoomId)
);

-- Bảng Tickets
CREATE TABLE Tickets (
    TicketId INT PRIMARY KEY IDENTITY(1,1),
    ShowtimeId INT NOT NULL,
    CustomerId INT NOT NULL,
    SeatNumber NVARCHAR(10) NOT NULL,
    Price DECIMAL(18,2) NOT NULL,
    BookingDate DATETIME DEFAULT GETDATE(),
    IsPaid BIT DEFAULT 0,
    IsCancelled BIT DEFAULT 0,
    PaymentMethod NVARCHAR(50),
    FOREIGN KEY (ShowtimeId) REFERENCES Showtimes(ShowtimeId),
    FOREIGN KEY (CustomerId) REFERENCES Customers(CustomerId)
);

-- Insert dữ liệu mẫu
INSERT INTO Movies (Title, Genre, Duration, Director, Description, ReleaseDate)
VALUES 
(N'Avengers: Endgame', N'Action', 181, N'Russo Brothers', N'Siêu phẩm Marvel', '2019-04-26'),
(N'Titanic', N'Romance', 195, N'James Cameron', N'Chuyện tình trên tàu Titanic', '1997-12-19');

INSERT INTO Cinemas (Name, Address, PhoneNumber, TotalRooms)
VALUES 
(N'CGV Vincom', N'123 Nguyễn Huệ, Q1, TP.HCM', N'0281234567', 10),
(N'Lotte Cinema', N'456 Lê Lợi, Q1, TP.HCM', N'0287654321', 8);
```

## Sử dụng Entity Framework Code First Migrations

Entity Framework Code First Migrations cho phép bạn tự động tạo và cập nhật database từ code models. Dưới đây là hướng dẫn chi tiết:

### 1. Cài đặt Package Manager Console

Mở Package Manager Console trong Visual Studio: **Tools → NuGet Package Manager → Package Manager Console**

### 2. Enable Migrations

Chạy lệnh sau để kích hoạt migrations cho dự án:

```powershell
Enable-Migrations
```

Lệnh này sẽ tạo thư mục `Migrations` trong dự án và file `Configuration.cs`

### 3. Cấu hình Migrations

Mở file `Migrations/Configuration.cs` và cấu hình như sau:

```
namespace CinemaManagement.Migrations
{
    using System;
    using System.Data.Entity.Migrations;

    internal sealed class Configuration : DbMigrationsConfiguration<CinemaManagement.Models.Database.CinemaDbContext>
    {
        public Configuration()
        {
            AutomaticMigrationsEnabled = false;
            ContextKey = "CinemaManagement.Models.Database.CinemaDbContext";
        }

        protected override void Seed(CinemaManagement.Models.Database.CinemaDbContext context)
        {
            // Thêm dữ liệu mẫu
            context.Movies.AddOrUpdate(
                m => m.Title,
                new Models.Entities.Movie
                {
                    Title = "Avengers: Endgame",
                    Genre = "Action",
                    Duration = 181,
                    Director = "Russo Brothers",
                    Description = "Siêu phẩm Marvel",
                    ReleaseDate = new DateTime(2019, 4, 26),
                    IsActive = true
                },
                new Models.Entities.Movie
                {
                    Title = "Titanic",
                    Genre = "Romance",
                    Duration = 195,
                    Director = "James Cameron",
                    Description = "Chuyện tình trên tàu Titanic",
                    ReleaseDate = new DateTime(1997, 12, 19),
                    IsActive = true
                }
            );

            context.Cinemas.AddOrUpdate(
                c => c.Name,
                new Models.Entities.Cinema
                {
                    Name = "CGV Vincom",
                    Address = "123 Nguyễn Huệ, Q1, TP.HCM",
                    PhoneNumber = "0281234567",
                    TotalRooms = 10,
                    IsActive = true
                },
                new Models.Entities.Cinema
                {
                    Name = "Lotte Cinema",
                    Address = "456 Lê Lợi, Q1, TP.HCM",
                    PhoneNumber = "0287654321",
                    TotalRooms = 8,
                    IsActive = true
                }
            );

            context.SaveChanges();
        }
    }
}
```

### 4. Tạo Migration đầu tiên

Chạy lệnh sau để tạo migration từ models:

```powershell
Add-Migration InitialCreate
```

Lệnh này sẽ tạo file migration trong thư mục `Migrations` với code để tạo tất cả các bảng.

### 5. Xem SQL Script

Để xem SQL script mà migration sẽ thực thi mà không apply vào database:

```powershell
Update-Database -Script -SourceMigration:$InitialDatabase -TargetMigration:InitialCreate
```

Hoặc để xem script từ trạng thái hiện tại:

```powershell
Update-Database -Script
```

Script sẽ được hiển thị trong Package Manager Console và bạn có thể copy để lưu thành file .sql

### 6. Apply Migration vào Database

Chạy lệnh sau để tạo/cập nhật database:

```powershell
Update-Database
```

Lệnh này sẽ:

- Tạo database nếu chưa tồn tại
- Chạy tất cả các migrations chưa được apply
- Thực thi phương thức `Seed()` để thêm dữ liệu mẫu

### 7. Các lệnh Migrations hữu ích khác

```powershell
# Tạo migration mới khi có thay đổi models
Add-Migration TenMigration

# Rollback migration gần nhất
Update-Database -TargetMigration:TenMigrationTruocDo

# Xem danh sách các migrations đã apply
Get-Migrations

# Tạo lại database từ đầu
Update-Database -TargetMigration:$InitialDatabase
Update-Database

# Export SQL script ra file
Update-Database -Script > C:\Scripts\CinemaDB.sql
```

### 8. Cấu trúc DbContext với Code First

Cập nhật `CinemaDbContext.cs` để sử dụng Code First:

```
using System.Data.Entity;
using CinemaManagement.Models.Entities;

namespace CinemaManagement.Models.Database
{
    public class CinemaDbContext : DbContext
    {
        public CinemaDbContext() : base("name=CinemaConnection")
        {
            // Tự động tạo database nếu chưa tồn tại
            Database.SetInitializer(new MigrateDatabaseToLatestVersion<CinemaDbContext, Migrations.Configuration>());
        }

        public DbSet<Movie> Movies { get; set; }
        public DbSet<Cinema> Cinemas { get; set; }
        public DbSet<Room> Rooms { get; set; }
        public DbSet<Customer> Customers { get; set; }
        public DbSet<Showtime> Showtimes { get; set; }
        public DbSet<Ticket> Tickets { get; set; }

        protected override void OnModelCreating(DbModelBuilder modelBuilder)
        {
            // Cấu hình relationships và constraints
            modelBuilder.Entity<Room>()
                .HasRequired(r => r.Cinema)
                .WithMany(c => c.Rooms)
                .HasForeignKey(r => r.CinemaId);

            modelBuilder.Entity<Showtime>()
                .HasRequired(s => s.Movie)
                .WithMany(m => m.Showtimes)
                .HasForeignKey(s => s.MovieId);

            modelBuilder.Entity<Showtime>()
                .HasRequired(s => s.Room)
                .WithMany(r => r.Showtimes)
                .HasForeignKey(s => s.RoomId);

            modelBuilder.Entity<Ticket>()
                .HasRequired(t => t.Showtime)
                .WithMany(s => s.Tickets)
                .HasForeignKey(t => t.ShowtimeId);

            modelBuilder.Entity<Ticket>()
                .HasRequired(t => t.Customer)
                .WithMany(c => c.Tickets)
                .HasForeignKey(t => t.CustomerId);

            // Cấu hình decimal precision
            modelBuilder.Entity<Showtime>()
                .Property(s => s.BasePrice)
                .HasPrecision(18, 2);

            modelBuilder.Entity<Ticket>()
                .Property(t => t.Price)
                .HasPrecision(18, 2);

            base.OnModelCreating(modelBuilder);
        }
    }
}
```

### 9. Workflow làm việc với Migrations

1. Thay đổi hoặc thêm mới Entity classes trong thư mục `Models/Entities/`
2. Chạy `Add-Migration TenMigration` để tạo migration
3. Kiểm tra file migration được tạo ra trong thư mục `Migrations/`
4. Chạy `Update-Database -Script` để xem SQL trước khi apply (tùy chọn)
5. Chạy `Update-Database` để apply changes vào database
6. Test ứng dụng để đảm bảo mọi thứ hoạt động đúng

<aside>
💡 **Lợi ích của Code First Migrations:**

- Tự động tạo SQL script từ C# models
 Version control cho database schema
 Dễ dàng rollback changes
 Tự động sync giữa code và database
 Seed data tự động
 Làm việc nhóm hiệu quả hơn
</aside>

<aside>
⚠️ **Lưu ý quan trọng:**

- Luôn backup database trước khi chạy migrations trên production
 Kiểm tra SQL script được generate trước khi apply
 Không xóa các file migrations đã được apply vào database
 Sử dụng

`-Verbose` flag để xem chi tiết quá trình migration

</aside>

## Hướng dẫn chạy dự án

1. **Cài đặt SQL Server:** Đảm bảo SQL Server đã được cài đặt trên máy
2. **Tạo Database:** Chạy SQL script ở trên để tạo database và tables
3. **Cập nhật Connection String:** Sửa `YOUR_SERVER_NAME` trong App.config thành tên SQL Server của bạn
4. **Cài đặt NuGet Packages:**
    - EntityFramework (version 6.x)
    - System.Data.SqlClient
5. **Build và Run:** Build solution và chạy ứng dụng

<aside>
💡 **Lưu ý:** Code trên là template cho phần Movie Management. Bạn có thể áp dụng cấu trúc tương tự cho các features khác (Cinema, Showtime, Ticket, Customer Management) bằng cách thay đổi Entity và logic xử lý tương ứng.

</aside>