Adding notice to pay:

>create table noticetopay (
>  id varchar(50) primary key,
>  paymentInformationId varchar(50) not null,
>  notifiedat timestamp,
>  receiptnumber varchar(20),
>  amount bigint not null,
>  amountgst bigint not null,
>  description varchar(512) not null,
>  exported varchar(50) not null,
>);