Тут пишите советы и лучшие практики для работы с Entity Framework

# Не используйте сущности как объекты передачи и хранения данных

**Почему?** Потому что объекты БД живут **ТОЛЬКО пока жива модель (MainModel)**. А MainModel удаляется когда:
- завершается блок using
   или
- вызывается Dispose() у модели

Сохраняйте и передавайте ID сущностей, это намного безопаснее

Используйте сущности EF только когда контекст открыт:
Правильно ✅ Безопасно ✅ Предсказуемо ✅ 
```cs
//Form66.cs
public partial class Form66 : Form
{
	...
	private void addButton_Click(object sender, EventArgs e)
	{
		using(MainModel model = new MainModel())
		{
			Product product;
			//Как-то получаем нужный нам продукт
			
			productEdit = new ProductEdit(product.productId); //Передаём просто Id объекта ✅
			productEdit.Show();
		}
	}
	...
}

...
//ProductEdit.cs
public partial class ProductEdit : Form
{
    private int productId;
    
    public ProductEdit(int productId)
    {
        InitializeComponent();
        this.productId = productId; // Сохраняем просто Id объекта
    }
	...
}
```
Щмерть в нищите ❌❌❌:
```cs
//Form66.cs
public partial class Form66 : Form
{
	...
	private void addButton_Click(object sender, EventArgs e)
	{
		using(MainModel model = new MainModel())
		{
			Product product;
			//Как-то получаем нужный нам продукт
			
			productEdit = new ProductEdit(product); //Передаём сам объект БД ❌
			productEdit.Show();
		}
		// Product удаляется вместе с моделью, он тут уже может быть NULL ❗
	}
	...
}

...
//ProductEdit.cs
public partial class ProductEdit : Form
{
    private Product product; // при дальнейшем исползовании он может оказаться NULL, хотя мы его и записывали в переменную ❗
    
    public ProductEdit(Product product)
    {
        InitializeComponent();
        this.productId = productId; // Сохраняем просто объект БД ❌
    }
	...
}
```

# Для каждой операции создавайте новый контекст (модель)