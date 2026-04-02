# MC-user-menu-zip-unzip-functionality
Add zip/unzip functionality to user menu Midnight Commander

+ ! t t
z       Zip or unzip current file
        if [ %x = "zip" ]; then
            unzip %f
        else
            zip -r %b.zip %f
        fi

+ t t
z       Zip selected(tagged) files
        echo -n "Archive name [archive]: "
        read filename
        [ "$filename"x = x ] && filename="archive"
        zip -r "$filename".zip %t


#<https://softpanorama.org/OFM/MC/user_menu.shtml>
