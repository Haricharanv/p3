Program 3 - Simple Flask App in Docker

1. Clone and open folder
   git clone https://github.com/haricharanv/p3.git
   cd p3

2. Build Docker image
   docker build -t p3 .

3. Run container
   docker run -d -p 5000:5000 --name p3 p3
   (if port 5000 is busy, use: docker run -d -p 5001:5000 --name p3 p3)

4. Check image and container
   docker images
   docker ps

5. Test output
   curl http://localhost:5000
   or open http://localhost:5000 in browser

6. View logs (optional)
   docker logs p3

7. Cleanup
   docker rm -f p3
   docker rmi p3
