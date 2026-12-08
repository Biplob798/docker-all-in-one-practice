docker.exe build -t image1 .    

docker.exe history alpine     

docker.exe pull alpine 

docker.exe history alpine    

docker.exe history image1  

cat Dockerfile 

docker.exe ps -a  



docker.exe pull ubuntu:22.04                                                                                                                                                    
docker.exe build -t image2 .                                                                                                                                                    
docker.exe history image2                                                                                                                                                       
docker.exe history ubuntu:22.04    

docker.exe run -it image2 /bin/bash    