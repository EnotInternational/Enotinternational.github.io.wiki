UserControl - пользовательский элемент управления блин

# Создание

<img width="961" height="343" alt="image" src="https://github.com/user-attachments/assets/da860de7-537f-44b4-a75a-9db827ca1184" />

# Поведение
Это в 99% случаев в UserControl можно сделать то же, что и в форме. Но UserControl не может существовать отдельно от формы. Он - её часть, как какой-нибудь Button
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

# Пример
<img width="459" height="122" alt="image" src="https://github.com/user-attachments/assets/39456587-d801-46f3-bdd0-14963c0f5974" />
Сам UserControl:

```cs
public partial class ProductViewControl : UserControl
{

    // Событие, на которое подписывается создавшая UserControl форма дабы узнать когда кнопка Delete была нажата
    public event Action OnDeleted; 

    // Экземпляр формы редактирования продукта
    ProductEdit productEdit;

    //Id продукта для этой формы
    private int productId;
    public ProductViewControl(int productId)
    {
        InitializeComponent();
        this.productId = productId;
    }

    private void UpdateViewFromProduct()
    {
        using (MainModel model = new MainModel())
        {
            Product product = model.Product.Find(productId);
            nameTextBox.Text = product.ProductName;
            priceLabel.Text = product.Price.ToString();
            TryLoadImage(product);
        }
        
    }
    private void orderButton_Click(object sender, EventArgs e)
    {
        //stub
    }

    protected override void Dispose(bool disposing)
    {
        base.Dispose(disposing);
        productEdit?.Close();
    }
    protected override void OnLoad(EventArgs e)
    {
        base.OnLoad(e);
        UpdateViewFromProduct();
    }
    private bool TryLoadImage(Product product)
    {
        if (String.IsNullOrEmpty(product.Image)) return false;

        string imagePath = $"F:/Projects/Images/{product.Image}";

        if (!File.Exists(imagePath)) return false;

        Image image = Image.FromFile(imagePath);

        pictureBox1.Image = image;
        return true;
    }

    private void editButton_Click(object sender, EventArgs e)
    {
        if(productEdit != null)
        {
            productEdit.SetProductId(productId);
            return;
        }

        productEdit = new ProductEdit(productId);
        productEdit.controlParent = false;
        productEdit.OnSaved += (_) => UpdateViewFromProduct();
        productEdit.Show();
    }

    private void deleteButton_Click(object sender, EventArgs e)
    {
        OnDeleted?.Invoke();
    }
}
```

Его использование (код в форме):

```cs
protected override void OnLoad(EventArgs e)
{
    base.OnLoad(e);

    using(MainModel model = new MainModel())
    {
        foreach (Product product in model.Product)
        {
            ProductViewControl view = new ProductViewControl(productId);
            view.OnDeleted += () => OnProductDeleted(view); 
            
            // Не обязательно. Подписываемся на событие OnDeleted формы 
            // (мы объявляли его в коде UserControl выше для того чтобы понять когда кнопка Delete на форме нажата
            productsLayout.Controls.Add(view);
        }
    }
}

private void OnProductDeleted(ProductViewControl view)
{
    productsLayout.Controls.Remove(view);
}
```

![[43767.png]]