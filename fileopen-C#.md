```c#
namespace App1
{
    public sealed partial class MainWindow : Window
    {
        private IntPtr m_hwnd;
        public MainWindow()
        {
            this.InitializeComponent();
            m_hwnd = WinRT.Interop.WindowNative.GetWindowHandle(this);
        }

        private void myButton_Click(object sender, RoutedEventArgs e)
        {
            myButton.Content = "Clicked";
        }

        private async void Button_Click(object sender, RoutedEventArgs e)
        {
            FileOpenPicker fp = new();
            fp.FileTypeFilter.Add("*");

            //Make folder Picker work in Win32
            WinRT.Interop.InitializeWithWindow.Initialize(fp, m_hwnd);

            Windows.Storage.StorageFile file = await fp.PickSingleFileAsync();
            hogeButton.Content = file != null ? file.Path : string.Empty;
        }
    }
}
```