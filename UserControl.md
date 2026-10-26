UserControl - пользовательский элемент управления блин

Создание:

<img width="961" height="343" alt="image" src="https://github.com/user-attachments/assets/da860de7-537f-44b4-a75a-9db827ca1184" />

### UserControl во много ведёт себя также как форма
У него есть:
* Конструктор, принимающий любые параметры:
```cs
public ProductViewControl(int productId)
{
    InitializeComponent();
    this.productId = productId;
} 
```
* OnLoad, вызывающийся при создании UserControl:
```cs
protected override void OnLoad(EventArgs e)
{
    base.OnLoad(e);
    UpdateViewFromProduct();
}
```
* Dispose, вызывающийся при удалении UserControl:
```cs
protected override void Dispose(bool disposing)
{
    base.Dispose(disposing);
}
```

UserControl сам по себе может иметь любые элементы формы, включая возможность связи с БД

К примеру сделаем вот такую хрень:

