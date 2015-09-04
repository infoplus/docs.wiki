# Overview
* InfoPlus Messenger System: Event-Driven Integration

# Events

| EventType | When | 典型用例
|:------------|:------------|:--------|
|INSTANCE_STARTING	|流程发起时，发起成功前 | 检查是否可发起;赋予初始化数据
|INSTANCE_STARTED	|发起成功后 | 持久化流程流水号等信息;关联第三方数据实体
|INSTANCE_COMPLETING	|流程即将结束时 | 此事件无效，原理上InfoPlus无法准确取得，请勿使用
|INSTANCE_COMPLETED	|流程结束以后| 持久化表单数据
|INSTANCE_KILLED	| 流程实例被终止以后 | 通知用户;处理第三方相关的业务逻辑
|STEP_EXPIRING	| 步骤/实例即将超时 | 干预超时行为：延期/忽略/终止
|STEP_EXPIRED	| 步骤/实例已超时 | 通知用户;处理第三方相关的业务逻辑
|STEP_RENDERING	| 页面即将渲染时 | 修改表单界面数据;追加代码表内容配合Select使用
|STEP_RENDERED	| 页面渲染成功后 | 暂不支持
|ACTION_CLICKING	| 动作点击以后/选步骤之前 | 验证表单数据 注：请在ACTION_DOING做相同验证
|ACTION_SAVING	| 即将保存草稿 | 验证表单数据给出错误提示
|ACTION_SAVED	| 存草稿成功后 | 无
|ACTION_DOING	| 步骤即将办理时 | 验证表单数据给出错误提示;更新表单数据
|ACTION_DONE	| 步骤办理成功以后 | 处理第三方相关的业务逻辑
|FIELD_CHANGING	| 表单字段变化 | 引起界面其他字段联动。 注：需配合字段的Event掩码配置一起使用
|FIELD_SUGGESTING | 外部代码表Suggest时 | 引起界面其他字段联动。 注：需配合字段的Event掩码一起使用
|ECHO | 系统保留 | 无


## FieldChanging

```java
public InfoPlusResponse onFieldChanging(InfoPlusEvent e) {
    SampleForm form = e.toBean(SampleForm.class);
    Object changedObject = null;
    if ("fieldRepeat1".equals(e.getChangingField())) { //某重复字段发生改变
        //1. 改变本行的其他字段
        RepeatGroup g = e.getChangingObject(form);
        g.setRepeat2("I am fieldRepeat2");
        changedObject = g; //正确
        changedObject = form; //也正确，但是低效
        //2. 改变上级非重复字段
        form.setNoRepeat1("I am fieldNoRepeat1");
        changedObject = form;
        //3. 追加行
        RepeatGroup g = new RepeatGroup();
        g.setRepeat1("I am fieldRepeat1");
        g.setRepeat2("I am fieldRepeat2");
        form.getRepeatGroups().add(g);
        changedObject = form; //正确
        changedObject = g; //错误
        //4. 删除本行
        RepeatGroup g = e.getChangingObject(form);
        form.getRepeatGroups().remove(g);
        changedObject = form; //正确
        changedObject = g; //错误
        //5. 改变其他行的字段
        RepeatGroup firstRow = form.getRepeatGroups().get(0);
        firstRow.setRepeat1("I am fieldRepeat1");
        changedObject = firstRow; //正确
        changedObject = form; //也正确，但是低效
    }
    if (changedObject == null) return null;
    return new InfoPlusResponse(e, changedObject);
}

```