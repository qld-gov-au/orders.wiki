Adding notice to pay:

>create table noticetopay (
>  id varchar(50) primary key,
>  paymentInformationId varchar(50) not null,
>  notifiedat timestamp,
>  receiptnumber varchar(20),
>  amount int not null,
>  amountgst int not null,
>  description varchar(512) not null
>);