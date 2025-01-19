## 源代码
---
（` $scope.uploadFile = function(){
let checkFlag = true;
let filesList= $('#fileInput') [0].files; 
console.log(filesList);
var errorMessageList = [];

if (filesList. length==0）{
errorMessageList.push(getMessage（”请选择文件。”））；
}
angular.forEach(filesList, function (file) {
var fileData = file;

var errorMessage = checkCsvIitem(fileData);
if (errorMessage.length › 0){
errorMessageList .push(errorMessage);
}
});

if (errorMessageList.length>0){
modalService.errorMsgOpen({
context: {
msgList: errorMessageList;
｝);
return; 
}
if (errorMessageList. length == 0) {
 modalService.confirmationOpen ({
context:{
 msg:"csw读取完成。继续吗？”,
type: 3
}
}).then (function (){ uploadesvFile (filesList);
}, onClase）；
｝
}


function checkCsvItem(file){
if(!file.name.match（”.csv$'）){
errorMessageList.push （getMessage（”请指定文件后缀是{0｝。”，'csv'））;
//ファイルサイズが0の場合
if （file.size == 0）｛
errorMessageList.push(getMessage（”{0｝文件大小是0。”，file.name））；
if(window-File && window-FileReader && window-FileList && window Blob) {
//
var reader = new FileReader ()；
reader.readAsText(file,"utf-8");
reader.onload = function(e) {
rows = e.target result .replace(/r?/n/g, '/n') -split ('/n');
console.log(rows);
var index = rows.length;
while (index--){
if (isEmpty(rows[index])) {
rows.splice(index, 1);
}else { 
break;
}
//
ヘッダ行チェックイ
if(rows.length == 1){
errorMessageList.push(getMessage（”请确认文件是否有数据。文件名：{0｝”,file.name));
}
if (rows.length > 1) {
for (var i = 0, row; (row = rowstil) != null; i++) {
var cols = row.replace (//"/g,").split(',');
if(CSV _COLUMN_COUNT != cols.length) {
// 
if(i==0){
erroriessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0}”，file.name）);
｝else{
errorMessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0},{1}行目”，file.name, i）);
break；
}

｝
return errorMessageList; 

}

`）

### 修改方案1：


（`
$scope.uploadFile = function(){
let checkFlag = true;
let filesList= $('#fileInput') [0].files; 
console.log(filesList);
var errorMessageList = [];

if (filesList. length==0）{
errorMessageList.push(getMessage（”请选择文件。”））；
}
angular.forEach(filesList, function (file) {
var fileData = file;

var errorMessage = checkCsvIitem(fileData).then((errors)=>{
if (errors.length › 0){
errorMessageList.push(errors);
})
}
if (errorMessage.length › 0){
errorMessageList .push(errorMessage);
}
});

if (errorMessageList.length>0){
modalService.errorMsgOpen({
context: {
msgList: errorMessageList;
｝);
return; 
}
if (errorMessageList. length == 0) {
 modalService.confirmationOpen ({
context:{
 msg:"csw读取完成。继续吗？”,
type: 3
}
}).then (function (){ uploadesvFile (filesList);
}, onClase）；
｝
}


function checkCsvItem(file){
if(!file.name.match（”.csv$'）){
errorMessageList.push （getMessage（”请指定文件后缀是{0｝。”，'csv'））;
//ファイルサイズが0の場合
if （file.size == 0）｛
errorMessageList.push(getMessage（”{0｝文件大小是0。”，file.name））；
if(window-File && window-FileReader && window-FileList && window Blob) {
return new Promise(resolve,reject)=>{
var reader = new FileReader ()；

reader.onload = function(e) {
rows = e.target result .replace(/r?/n/g, '/n') -split ('/n');
console.log(rows);
var index = rows.length;
while (index--){
if (isEmpty(rows[index])) {
rows.splice(index, 1);
}else { 
break;
}
//
ヘッダ行チェックイ
if(rows.length == 1){
errorMessageList.push(getMessage（”请确认文件是否有数据。文件名：{0｝”,file.name));
}
if (rows.length > 1) {
for (var i = 0, row; (row = rowstil) != null; i++) {
var cols = row.replace (//"/g,").split(',');
if(CSV _COLUMN_COUNT != cols.length) {
// 
if(i==0){
erroriessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0}”，file.name）);
｝else{
errorMessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0},{1}行目”，file.name, i）);
break；
}
（i==0）｛

continue; 
}
var colInfo = undefined;
//．必须check
//ordercode
colInfo = COLUMN ['orderCode'];
if (isEmpty(cols[colInfo.index])) {
errorMessageList.push(getMessage(CRAKU_PORTRESERVE _E10001, colInfo.name, file.name, i));
}
// 种类
colInfo = COLUMN['reserveType']; 
I
if (isEmpty(cols[colInfo.index])){
errorMessageList.push(getMessage(CRAKU_PORTRESERVE_E10001, colInfo-name, file-name, i)); 
}
resolve(errorMessageList);
}
reader.readAsText(file,"utf-8");
}

}

`）



### 修改方案2：


（`
$scope.uploadFile = function(){
let checkFlag = true;
let filesList= $('#fileInput') [0].files; 
console.log(filesList);
var errorMessageList = [];

if (filesList. length==0）{
errorMessageList.push(getMessage（”请选择文件。”））；
}
angular.forEach(filesList, function (file) {
var fileData = file;

var errorMessage = checkCsvIitem(fileData,function(errors){
if (errors.length › 0){
errorMessageList.push(errors);
})
})
if (errorMessage.length › 0){
errorMessageList .push(errorMessage);
}
});

if (errorMessageList.length>0){
modalService.errorMsgOpen({
context: {
msgList: errorMessageList;
｝);
return; 
}
if (errorMessageList. length == 0) {
 modalService.confirmationOpen ({
context:{
 msg:"csw读取完成。继续吗？”,
type: 3
}
}).then (function (){ uploadesvFile (filesList);
}, onClase）；
｝
}


function checkCsvItem(file,callback){
if(!file.name.match（”.csv$'）){
errorMessageList.push （getMessage（”请指定文件后缀是{0｝。”，'csv'））;
//ファイルサイズが0の場合
if （file.size == 0）｛
errorMessageList.push(getMessage（”{0｝文件大小是0。”，file.name））；
if(window-File && window-FileReader && window-FileList && window Blob) {
return new Promise(resolve,reject)=>{
var reader = new FileReader ()；

reader.onload = function(e) {
rows = e.target result .replace(/r?/n/g, '/n') -split ('/n');
console.log(rows);
var index = rows.length;
while (index--){
if (isEmpty(rows[index])) {
rows.splice(index, 1);
}else { 
break;
}
//
ヘッダ行チェックイ
if(rows.length == 1){
errorMessageList.push(getMessage（”请确认文件是否有数据。文件名：{0｝”,file.name));
}
if (rows.length > 1) {
for (var i = 0, row; (row = rowstil) != null; i++) {
var cols = row.replace (//"/g,").split(',');
if(CSV _COLUMN_COUNT != cols.length) {
// 
if(i==0){
erroriessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0}”，file.name）);
｝else{
errorMessageList.push(getMessage（"CSV文件字段数量不正确。文件名：{0},{1}行目”，file.name, i）);
break；
}
（i==0）｛

continue; 
}
var colInfo = undefined;
//．必须check
//ordercode
colInfo = COLUMN ['orderCode'];
if (isEmpty(cols[colInfo.index])) {
errorMessageList.push(getMessage(CRAKU_PORTRESERVE _E10001, colInfo.name, file.name, i));
}
// 种类
colInfo = COLUMN['reserveType']; 
I
if (isEmpty(cols[colInfo.index])){
errorMessageList.push(getMessage(CRAKU_PORTRESERVE_E10001, colInfo-name, file-name, i)); 
}
callback(errorMessageList);
}
reader.readAsText(file,"utf-8");
}

}

`）