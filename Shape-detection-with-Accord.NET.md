1. Load image
using filename and assembly.GetManifestResourceStream

2. Turn image into bitmap
using Bitmap class  
` Bitmap bitmap = new Bitmap(assembly.GetManifestResourceStream("SampleApp." + embeddedFileName));`  

3. Turn bitmap into BitmapData
* using Bitmap.LockBits  
* BitmapData: specifies the attributes of the Bitmap, such as size, pixel format, the starting address of the pixel data in memory, and length of each scan line (stride).   
`BitmapData bitmapData = bitmap.LockBits(ImageLockMode.ReadWrite);`  

4. Make background black
* Using ColorFiltering
* ColorFiltering.ApplyInPlace looks for pixels within a certain color range and turns everything else black  
`colorFilter.ApplyInPlace(bitmapData)`  

5. Find blobs (objects)
* Using BlobCounter class
* blobcounter can be set with a minimum size objects need to have
* blobcounter.GetObjectsInformation pushes every blob's info into an array blobs  
`Blob[] blobs = blobCounter.GetObjectsInformation();`  

6. Find number of quadrilaterals in blobs
* Loop over blobs
* For each blob:
  a) create a list with its edge points: 
    `List<IntPoint> edgePoints = blobCounter.GetBlobsEdgePoints(blobs[i]);`
  b) check its shape using SimpleShapeChecker  
   `SimpleShapeChecker.IsQuadrilater(edgePoints)`  
  c) increase quadrilaterals counter

