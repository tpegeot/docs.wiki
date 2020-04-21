Converting a jpg file to a pdf file : 

`thomas@gentoo ~ % convert path_to_jpg_file.jpg path_to_pdf_file.pdf`

Joining pdf files with "printing" optimization : 

`thomas@gentoo ~ % gs -dNOPAUSE -sDEVICE=pdfwrite -dPDFSETTINGS=/printer -sOUTPUTFILE=large_file.pdf file1.pdf file2.pdf`

Creating an empty pdf file : 

`thomas@gentoo ~ % echo "" | ps2pdf -sPAPERSIZE=a4 - empty_pdf_page.pdf`

=> see https://unix.stackexchange.com/questions/15992/how-do-i-insert-a-blank-page-into-a-pdf-with-ghostscript-or-pdftk#comment213971_15995