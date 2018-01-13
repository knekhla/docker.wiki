deleting a list of images

docker images  | grep version | grep -v version10 > images.txt && for img in  $( awk -F" " '{print $3}' /root/images.txt ) ; do docker rmi -f $img; done
