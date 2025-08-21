# Code-for-Google-Bin-Retrieval
Request
{
"mercid":"BDMERCID",
"amount":"2.00",
"currency":"356",
"txn_process_type":"3ds",
"card":{
"number":"5400000000000005"
},
"emi_tenure": "3"
}

Response
{
"objectid":"bin_details",
"mercid":"BDMERCID",
"amount":"2.00",
"currency":"356",
"bin_range_start":"54000000",
"bin_range_end":"54000099",
"bin_type":"card",
"txn_process_type":"3ds",
"card":{
"network":"MASTER",
"type":"CREDIT",
"issuer":"State Bank of India",
"country":"IND"
},
"eligible_for_si":false,
"eligible_for_emi":true,
"emi":{
"bankid":"NA",
"narration":"EMI Processing may take upto 8 working days",
"min_amount":"1.00",
"emi_tenure_details":[
{
"emi_tenure":"3",
"rate":"16.00",
"emi_amount":"0.67",
"interest_amount":"0.06",
"product_id":"SBI3EMI"
}
]
}
}

