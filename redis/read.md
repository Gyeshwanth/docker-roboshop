already running in server with based docker run -d --name redis redis:7




for dir in user cart  shipping; do cd "$dir" && docker build -t "$dir" . && docker run -d --name "$dir" --network roboshop "$dir" || break; cd ..; done