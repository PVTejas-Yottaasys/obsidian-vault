aws iot list-things
- SKI_OrangePI_Device1 - CarolStream
- Jetsonskidevice1 - SKI
# list tunnels
aws iotsecuretunneling list-tunnels

# create tunnel
aws iotsecuretunneling open-tunnel --destination-config thingName=SKI_OrangePI_Device1,services=SSH --description "Tunnel for remote SSH access" --timeout-config maxLifetimeTimeoutMinutes=720

# rotate tunnel
aws iotsecuretunneling rotate-tunnel-access-token --tunnel-id <tunnel_id> --client-mode ALL --destination-config thingName=SKI_OrangePI_Device1,services=SSH

# run local proxy
`docker run --rm -it -p 5555:5555 public.ecr.aws/aws-iot-securetunneling-localproxy/ubuntu-bin:latest -r us-east-1 -s 5555 --destination-client-type V1 -b 0.0.0.0 --capath /etc/ssl/certs -t <source_atoken>`

# ssh
ssh -v -p 5555 orangepi@localhost