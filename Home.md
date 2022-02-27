# Flow การทำงานของระบบ

### 1. User เข้ามาหน้าแรกระบบจะแสดงรายการสิ้นค้า 5 ชิ้น (User สามารถค้นหาชื่อสินค้าที่ต้องการได้)
> API ที่เกี่ยวข้อง
> * `GET	/api/v1/product?search={query}`

### 2. User กดเข้าดูสินค้า ระบบจะแสดงข้อมูลรายละเอียดของสิ้นค้า
> API ที่เกี่ยวข้อง
> * `GET	/api/v1/product/{productId}`
> <br>กรณีไม่พบ Product ใน DB ระบบจะแสดง Error "Product not found"
### 3. User กดเพิ่มสินค้าลงตะกร้่า 
> API ที่เกี่ยวข้อง
> * `POST	/api/v1/basket	`
### 4. User เข้าดูสิ้นค้าทั้งหมดที่มีในตะกร้า ระบบจะแสดงสิ้นค้าที่ถูกเพิ่มในตะกร้า และแสดงราคารวมทั้งหมด
> API ที่เกี่ยวข้อง
> * `GET	/api/v1/basket/{userId}`
> <br>กรณีไม่พบ Basket ใน DB ระบบจะแสดง Error "Basket not found"
### 5. User กดชำระสินค้า ระบบจะนำไปสู่หน้า shipping และแสดงข้อมูลสินค้าทั้งหมดที่กำลังจะซื้อ รวมไปถึงระบบจะดึงที่อยู่ของ user ขึ้นมาโดยอัตโนมัติ
> API ที่เกี่ยวข้อง
> * `GET	/api/v1/user/{userId}`	
> * `GET	/api/v1/basket/{userId}`
> <br>กรณีไม่พบ Basket ใน DB ระบบจะแสดง Error "Basket not found"
> <br>กรณีไม่พบ User ใน DB ระบบจะแสดง Error "User not found"
### 6. User กดดำเนินการต่อ ระบบจะนำสู่หน้า payment ระบบจะให้ User กรอกข้อมูลบัตรเครดิต และ เลือกจำนวนของสินค้า 
> API ที่เกี่ยวข้อง
> * `POST	/api/v1/order/confirm`	
> <br>กรณี Payment Gateway ทำการชำระเงินไม่สำเหร็จ ระบบจะแสดง Error "Payment fail"
### 7. ระบบแสดงข้อมูลสรุปการสั่งซื้อ
> API ที่เกี่ยวข้อง
> * `POST	/api/v1/order/confirm`	
