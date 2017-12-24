### 多接口异步调用全部返回后继续后续逻辑

```javascript
Promise.all([
  axios({
    url: `/pc.php`,
    params: { fromPageId: 0, pageSize: 20, page: 1, method: 'suit.getChoiceness', page: 1 }
  }),
  axios({
    url: `/pc.php`,
    params: { fromPageId: 0, pageSize: 20, page: 1, method: 'suit.getChoiceness', page: 1 }
  })
]).then(resps => {
  // 请求A和请求B的返回在 resp的数组中，[resolveA, resolveB]  
})
```


### 快速查找数组中某个特定元素
``` javascript
var searchData = [{ id: 1, value: 'a1' }, { id: 2, value: 'a2' }]
searchData.find((n) => n.id == 2)
// 返回 { id: 2, value: 'a2' }
```