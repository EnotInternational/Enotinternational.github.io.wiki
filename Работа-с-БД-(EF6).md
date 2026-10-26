Тут пишите советы и лучшие практики для работы с Entity Framework

# Не используйте сущности как объекты передачи и хранения данных


Используйте сущности EF только когда контекст открыт:
Правильно ✅ Безопасно ✅ Предсказуемо ✅ 
```cs
//Form66.cs
public partial class Form66 : Form
{
	private void addButton_Click(object sender, EventArgs e)
	{
	    if(productEdit == null)
	    {
		    int productId = productIdNumbericUpDown.Value; // 
		    
		    using(MainModel model = new MainModel())
			{
				model
			}
	        productEdit = new ProductEdit();
	        productEdit.controlParent = false;
	        productEdit.OnSaved += (int productId) => CreateProductView(productId);
	        productEdit.Show();
	        return;
	    }
	}
}

...
//ProductEdit.cs
public partial class ProductEdit : Form
{
    public event Action<int> OnSaved;
    private int? productId;
    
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