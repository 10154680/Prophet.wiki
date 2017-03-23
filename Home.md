Welcome to the Prophet wiki!

# my design

## input

* TimeMirror

`TimeMirror{
long currentTime;//时间
Env  env;//环境
Self self;//自身
}`

`Env  {
Location location;//位置
Weather weather;//天气信息
}`

`Self {
Psychosis psychosis;//精神状态
PhysicalState physicalState;//身体状态
DressState dressState;//天气信息
}`

## output

* Decision

`Decision{
String detail;//决定 
}`