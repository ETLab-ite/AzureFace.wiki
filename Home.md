Welcome to the AzureFace wiki!

[教學參考](https://docs.microsoft.com/zh-tw/azure/cognitive-services/face/quickstarts/client-libraries?tabs=windows&pivots=programming-language-csharp)，以及[原始範例程式碼的 Github 倉庫](https://github.com/Azure-Samples/cognitive-services-quickstart-code/blob/master/dotnet/Face/FaceQuickstart.cs)

# 開發注意事項

## [Microsoft.Azure.CognitiveServices.Vision.Face](https://www.nuget.org/packages/Microsoft.Azure.CognitiveServices.Vision.Face/2.2.0-preview)

* 我透過連結當中的指令，在 Visual Studio 當中使用 NuGet 工具來安裝套件。
* 若是純粹使用 C# 來開發，到這裡應該就沒問題了，但在 Unity 當中使用則有不同的問題。
* 安裝後發現 Unity 的錯誤依然沒有消失，原因是需要在將套件的 dll 檔透過 Unity 的 Asset > Import New Asset 來載入。
* Windows 系統中，使用 NuGet 工具安裝後的套件會在 C:\Users\(user name)\.nuget\packages\ 當中， dll 檔則在相對應的套件資料夾當中。

![dll 檔位置圖示](./image/FaceDll.png)

![Import New Asset 位置圖示](./image/ImportNewAsset.png)

## 金鑰(Manage Keys) 與 端點(Endpoint)

* Request URL

https://{endpoint}/face/v1.0/identify

* Request headers

<table>
    <tr>
        <td>Key</td>
        <td>Value</td>
    </tr>
    <tr>
        <td>Content-Type</td>
        <td>Media type of the body sent to the API.</td>
    </tr>
    <tr>
        <td>Ocp-Apim-Subscription-Key</td>
        <td>Subscription key which provides access to this API. Found in your Cognitive Services accounts.</td>
    </tr>    
</table>

