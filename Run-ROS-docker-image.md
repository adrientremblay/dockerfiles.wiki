# Build
`docker build -t my-ros-k-app .`

# Run
`docker run -p 8000:11311 -it --rm --name my-running-app my-ros-k-app `

# Open another terminal of running image
`docker exec -it my-running-app bash`