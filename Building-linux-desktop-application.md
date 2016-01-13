### Issues with libudev.so.0 / libudev.so.1

Latest versions of nw apparently package libudev.so.1 now so next time we update, this shouldn't be necessary.

Until then, run the following command in piskel executable directory : ```sed -i 's/udev\.so\.0/udev.so.1/g' piskel```

### Mark as executable

Run the following command in piskel executable directory ```chmod +x piskel```