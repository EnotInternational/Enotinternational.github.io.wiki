Тут пишите советы и лучшие практики для работы с Entity Framework

# Не используйте сущности как объекты передачи и хранения данных


Используйте сущности EF только когда контекст открыт:
Правильно ✅ Безопасно ✅ Предсказуемо ✅ 
```cs
public partial class ProductEdit : AuthApp.BaseUserForm
{
    public event Action<int> OnSaved;
    private int? productId;
    public ProductEdit()
    {
        InitializeComponent();
    }
    public ProductEdit(int productId)
    {
        InitializeComponent();
        this.productId = productId;
    }
}
```
Щмерть в нищите ❌❌❌:
```cs
public partial class SomeClass: Form
{
	protected override void OnLoad(EventArgs e)
	{
	   base.OnLoad(e);
	
	   using(MainModel model = new MainModel())
	   {
		   foreach (Product product in model.Product)
		   {
			   CreateProductView(product.ProductID);
		   }
	   }
	}
   
	private void CreateProductView(int productId)
	{
		ProductViewControl view = new ProductViewControl(productId);
		view.OnDeleted += () => OnProductDeleted(view);
		productsLayout.Controls.Add(view);
	}
}
```