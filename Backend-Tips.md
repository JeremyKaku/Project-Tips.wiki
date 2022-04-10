1. check the file exist or in use

public static bool isFileInUse(string fileName)
{
    bool inUse = true;
    FileStream fs == null;
    
    try
    {
        fs = new FIleSteam (fileName, FileNode.Open, FileAccess.Read, FileShare.None);
        inUse = false;
    }
    catch
    {
    }
     finally
    {
        if(fs != null)
            fs.Close();
     }
     retrun inUse;
     }
}
