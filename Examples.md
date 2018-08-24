# Place for examples:

Imports LeptonicaSharp

Module LeptonicaTest
    Sub Main()
        Dim n As New LeptonicaSharp._AllFunctions
        Dim PIX As New LeptonicaSharp.Pix("Test.png")
        PIX.Save_AutoFormat("Test3.jp2", Enumerations.IFF.IFF_JP2)
        Dim SArr As LeptonicaSharp.Sarray = n.getFilenamesInDirectory("C:\")
        MsgBox(n.sarrayGetString(SArr, 1, 1))
    End Sub
End Module
