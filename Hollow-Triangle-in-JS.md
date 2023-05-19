str=""
for(i=1;i<=5;i++){
    for(j=0;j<i;j++){
        if(i==5){
            str+="*";
        }
        else{
            if(j==0 || j==i-1){
                str+="*";
            }
            else{
                str+=" ";
            }
        }
    }
    str+="\n";
}
console.log(str)
