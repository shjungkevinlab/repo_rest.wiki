---
### 거래내역 조회
+ URL : /api/selectTradeList  
+ param
  + row_start : 로우 조회 시작번호 0번부터 시작  
  + row_length : 로우 조회 갯수 (기본:10)  
  + trade : BUY(구매) / SELL(판매)  
  + trade_type : DEAL(이웃 거래) / SELL(전력 거래) / SHARE(나눔 거래)  
  + trade_stat : CANCEL(취소) / DONE(체결) / REQ(요청)  
+ receive
  + recordsTotal : 전체 수량  
  + recordsFiltered : 전체 수량  
  + data : 조회 데이터  

---
### 거래내역 등록
+ URL : /api/insertTrade
+ param :
  + req_id : 시퀀스  
  + trade : BUY(구매) / SELL(판매)  
  + trade_type : DEAL(이웃 거래) / SELL(전력 거래) / SHARE(나눔 거래)  
  + e_unit : 전력 단위 kWh  
  + amount : 전력양  
  + price : 단가  
  + value : 가격  
  + cr_user : 등록자 id  
+ receive  
  + data : 등록정보 및 t_id(거래소 거래내역 id)  

---
### 거래내역 수정
+ URL : /api/updateTrade
+ param
  + res_id : 시퀀스
  + trade_stat : CANCEL(취소) / DONE(체결) / REQ(요청)
  + up_user : 수정자 id
  + t_id : 거래소 거래내역 id
+ receive
  + data : 수정정보 및 t_id(거래소 거래내역 id)