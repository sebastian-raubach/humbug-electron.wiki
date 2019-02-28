# Bulk Image Renaming

[[img/humbug-bulk-image-renaming.png]]

Often when taking images of material, a barcode will be placed in the image to make association with the photographed material easier.

Humbug is able to extract that barcode from the image and automatically rename the image file based on the content of the barcode. This may be useful if you are digitizing old documents or plant specimen.

To use this functionality select `File > Bulk image renaming`.

Humbug will ask you to specify the folder containing your images ('Source folder') and a destination ('Target folder'). In case Humbug cannot find any barcode in the image (low image quality, barcode obscured, etc), you can specify what should happen with these images. They can either be skipped completely, or the original image can be copied to the destination without renaming.