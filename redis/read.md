already running in server with based docker run -d --name redis redis:7



run cmd for dir in user cart mysql shipping; do cd "$dir" && docker build -t "$dir" . && docker run -d --name "$dir" --network roboshop "$dir" || exit 1; cd ..; done