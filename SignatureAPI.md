# Signature 类型
```ruby
// Signature
{
  // 继承自 File 类型的属性 
  id: {uuid},         // FileAPI的文件Id
  name: {string},     // 文件名
  size: {int},        // 文件大小
  uri: {uri},         // 文件访问地址 
  mime: {string},     // 文件类型，仅支持 "application/pdf"
  createTime: {long}, // 文件创建时间 

  // 签章所需信息 
  seals: [ { 
    x: {int},              // 盖章位置横坐标
    y: {int},              // 盖章位置纵坐标 
    placeHolder: {string}, // 盖章位置占位符 
    signer: {
      account: {string},   // 签署人账号  
      name: {string},      // 签署人姓名
    }, 
    permission: {
      sealTypes: [{string}],   // 允许使用的签章类型列表
      sealIds: [{string}],     // 允许使用的签章Id列表
      signerIds: [{string}],   // 允许签名的用户账号列表
    }
    image: {uri},           // 印章图片
    description: {string},  // 印章描述 
    signature: {string},    // 印章的签名
    privateKey: {string},   // 印章的公钥
  } ]
}

```
