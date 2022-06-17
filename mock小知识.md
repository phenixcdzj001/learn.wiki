-- mock静态属性字段
Whitebox.setInternalState(instance, "类属性名称", Dt.mock(类名.class));

-- mock静态方法
PowerMockito.mockStatic(类.class);
类名 返回对象 = PowerMockito.mock(类名.class);
PowerMockito.when(类.方法(Mockito.any())).thenReturn(返回对象);

-- mock局部变量方法
类名 局部变量名称 = PowerMockito.mock(类名.class);