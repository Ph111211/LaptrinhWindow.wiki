# Hướng dẫn sử dụng Git khi làm việc nhóm.

# Nguyên tắc khi sử dụng Git để làm việc nhóm.

- Khi có update code mới lên nhánh chính( dev) có thể nhóm trưởng hay người merge code vào nhánh dev sẽ thông báo cho các thành viên để pull code mới từ nhánh dev về.
- Các thành viên sau khi code song nhiệm vụ trên nhánh được giao thì sẽ tạo 1 pull request, để reviewer là các thành viên còn lại ( để tất cả các thành viên được biết là sắp có update code mới trên nhánh chính) rồi chờ merge auto

# Sử dụng các câu lệnh Git CLI.

## Clone repo mới về local

- lên trang [github.com](http://github.com) để lấy đường dẫn remote repo
- sau đó mở terminal và gõ câu lệnh

```jsx
git clone <đường dẫn vừa copy> [<tên folder muốn đặt( nếu muốn)>] [-b <tên nhánh>]
```

## Pull code mới từ nhánh chính( dev)

```jsx
git pull origin dev
```

## Chuyển nhánh để code

- gõ câu lệnh

```jsx
git checkout <tên nhánh muốn chuyển>
```

## Commit code, push code lên remote(  [github.com](http://github.com) )

- Check trạng thái repo bằng câu lệnh

```jsx
git status
```

- stage các thay đổi của repo

```jsx
git add -A
```

hoặc cũng có thể stage thay đổi của 1 file cụ thể

```jsx
git add a.txt
```

- Commit các thay đổi mà bạn đã chấp nhận
    - Nếu như lúc đầu mà chọn stage thay đổi theo 1 file cụ thể thì sau khi  chạy song câu lệnh bên dưới có thể quay lại stage tiếp thay đổi nếu còn các thay đổi chưa stage

```jsx
git commit -m "<message commit>"
```

- Push code lên remote repo

```jsx
git push origin < tên nhánh >
```

VD : 

```jsx
git push origin CNM-01
```