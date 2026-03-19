# ffmpeg -i 1.mp4 -vf "scale=3840:2160:flags=lanczos" -c:v hevc_nvenc -preset p5 -rc vbr -cq 18 -b:v 0 -pix_fmt yuv420p -profile:v main -c:a copy output_4k.mp4
