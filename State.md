IState interface is intended for passing data from javascript EventSource. You can find example of embeding [here](https://github.com/landrisek/go-masala/blob/master/examples/State.go).
If you are using state together with [SqlBuilder](https://github.com/landrisek/go-masala/blob/master/SqlBuilder.go) methods Rows or Paginator, you can change where criteria in sql query by mutating Where property of IState interface. Do not forget to append queried common to your select statement as it is default defense against sql injection through post data.<br>
**Will not work as criteria**<br>
var state masala.State<br>
json.Unmarshal([]byte(parameters["masala"][0]), &state)<br>
state.Where["**myColumn =**"] = myValue<br>
message.builder.Table("myTable").Select("myOtherColumn").Rows(myLimit, &state)<br>
**Will not work as criteria**<br>
var state masala.State<br>
json.Unmarshal([]byte(parameters["masala"][0]), &state)<br>
state.Where["**myColumn =**"] = myValue<br>
message.builder.Table("myTable").Select("myOtherColumn, **myColumn**").Rows(myLimit, &state)<br>
Also note that compare operator is passed as key with column.