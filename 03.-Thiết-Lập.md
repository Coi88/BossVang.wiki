Tích chọn **Allow live trading** trong tab **Common**

![allow-trade](https://user-images.githubusercontent.com/131421734/233530217-ee57ab08-3eaa-4ab4-8587-8e302e8a777b.png)

Thiết lập các thông số chính trong tab **Inputs**

![settings](https://user-images.githubusercontent.com/131421734/233532613-3f7f5340-8780-4162-9fd9-f9c8c9b247ba.png)

**---Stop Loss Options---**
1. _SarSLModifier_: Số pip thêm vào khi tính toán STOPLOSS theo Parabolic SAR indicator. Nếu là vàng thì đặt giá trị là 10 cho 1 giá
2. _slManualModifier_: Tỷ lệ thêm vào giá STOPLOSS để đặt lệnh. Giả sử khi đặt SL là mất 2 USD và _slManualModifier_ là 0.5 thì sẽ mất thêm 2*0.5 = 1 USD nữa. Đặt là 0 thì chỉ mất 2 USD nếu SL thôi

**---Trade Bac Thang Options---**

1. _ladderEnabled_: chọn true nếu muốn tự động ra vào lệnh theo phương pháp bậc thang của Su Huynh
2. _freeMarginRatio_: tỷ lệ giữa free margin và margin để khi tài khoản nhỏ hơn tỷ lệ này thì không vào lệnh nữa
3. _maxLadderPos_: Số lựng vị thế lớn nhất có thể mở. Ví dụ đến L5 thì chọn đây là 5
4. _ladderInitStepPrice_: Khoảng giá đầu tiên tính từ giá mở cửa ( hoặc tâm giá tự nhập của ngày ) thì bắt đầu vào L1
5. _ladderStepPrice_: Khoảng giá để vào các L tiếp theo
6. _nextLevelTPModify_: Khoảng giá để tính TP cho L tiếp theo so với L cao nhất với BUY vào L thấp nhất với SELL. Thiết lập này để đảm bảo rằng điểm TP của các L tiếp theo luôn lớn hơn (BUY) hoặc nhỏ hơn (SELL) so với L đầu tiên.
7. _numPosCloseOthers_: Số lượng L cần thiết để cắt các L trước đó khi đạt mức profit nào đó ( thiết lập dưới ). Giả sử có 2 L và muốn cắt L1 nếu L1 có lợi nhuận nhỏ thì đặt là 2, muốn 3 L thì mới cắt 2L còn lại thì đặt là 3
8. _ladderCloseOthersProfit_: Mức lợi nhuận cần thiết để cắt các L trước đó. Giả sử bằng 0 thì là cắt hoà các L trước
9. _ladderTPRR_: Tỷ lệ R:R so với _ladderStepPrice_. Giả sử _ladderStepPrice_ là 5 giá và _ladderTPRR_ là 2 thì TP tính toán sẽ là 2*5=10 giá. 
Và TP tính toán này cho các L tiếp theo sẽ lớn hơn L1 khoảng giá là: _nextLevelTPModify_
10. _ladderSLAll_: Khoảng gía chênh so với L cuối cùng thì sẽ cắt toàn bộ L. Đặt là 0 thì sẽ không làm gì hết - nhưng có thể cháy TK nếu đi không đúng VOL hoặc giá chạy quá mạnh.
11. _ladderCheckCandle_: Chọn true nếu muốn BUY khi cây nến trước đó là xanh và SELL khi cây nến trước đó là đỏ
12. _ladderVolumeModify_: Hệ số để tính toán VOL cho các L tiếp theo. Giả sử bằng 2 thì các L tiếp theo sẽ nhân 2 VOL của L trước đó. Lưu ý đặt lớn hơn bằng 2 thì cần vốn rất lớn, backtest với 0.01 lot ban đầu thì cần 500000USD vốn với đòn bẩy 1:100 thì mới không cháy sau 2 năm.
13. _ladderVolumeAddition_: Khối lượng sẽ cộng vào các L sau so với L trước đó. Giả sử VOL ban đầu là 0.01 và thiết giá trị này là 0.02 thì khối lượng các L sau sẽ là: L2: 0.03, L3: 0.05, L4: 0.07, L5: 0.09 ...
14. _ladderMaxVol_: Khối lượng lớn nhất cho 1 lệnh
15. _ladderUseYesterdayAveragePrice_: Chọn tru để dùng giá trung bình của ngày trước đó làm tâm giá thay vì dùng giá mở của để tính toán điểm vào L1
16. _ladderTamGiaInp_: Nhập tâm giá thủ công. Khi trong ngày mình tìm được tâm giá chính xác thì nhập vào đây để xác định điểm vào lệnh cho L1. 
17. _ladderMaxBuyPrice_: Giá cao nhất có thể BUY. Sẽ không vào buy L1 nếu giá cao hơn giá này
18. _ladderMinSellPrice_: Giá thấp nhất có thể SELL. Sẽ không vào sell L1 nếu giá thấp hơn giá này

Lưu ý là khi trade theo bậc thang thì khối lượng ban đầu sẽ là 0.01. Nếu muốn thay đổi khối lượng này thì dùng trường nhập Lot trên bảng đặt lệnh

![lot](https://user-images.githubusercontent.com/131421734/233536933-3a38186a-8837-4311-b163-a5371b832aa3.png)
