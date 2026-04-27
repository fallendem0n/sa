textbox yazılan isim -> checkbox olusturacak konumlanacak en fazla 3 tane secilebilecek menüsü olacak  -> 3 ten fazla secim yapılamayacak



 int x = 10;
 private void button1_Click(object sender, EventArgs e)
 {
     if (panel1.Controls.Count > 10)
     {
         MessageBox.Show("Daha fazla ekleyemezsiniz");
         return;
     }

     CheckBox dynamicCheckBox = new CheckBox();

     dynamicCheckBox.Text = textBox1.Text;
     dynamicCheckBox.AutoSize = true;


     dynamicCheckBox.Location = new System.Drawing.Point(10, x);

     x += 25;

     panel1.Controls.Add(dynamicCheckBox);

 }
