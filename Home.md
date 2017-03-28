Welcome to the javascript wiki!

var x = {"data": [
        [
            7,
            13,
            17,
            6
        ],
        [
            7,
            11,
            8,
            8
        ],
        [
            0,
            3,
            1,
            0
		]			
    ]
var mulValue,arr =[];
for(var i= 0;i<x.data[0].length;i++){
 mulValue= x.data[0][i] * 100;
 getTotalValue(x.data,mulValue,x.data[0][i],i )
}
function getTotalValue(data,value,item,i){
 for(var j =1; j<x.data.length; j++){
  item += x.data[j][i];   
 }
 arr.push(mulValue/item);
}