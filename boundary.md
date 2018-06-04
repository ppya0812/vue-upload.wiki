Welcome to the vue-upload wiki!

// 手动拼接reques payload
   >  let boundary = '------------------------' + Date.now().toString(16)
>     let fileData = "--" + boundary
>                   + "\r\nContent-Disposition: form-data; name=\"file\"; filename=\"1.jpeg\""
>                   + "\r\nContent-Type: image/jpeg"
>                   + "\r\n\r\n" + params.file + "\r\n"
>     fileData += "--" + boundary + "--\r\n"
>     let nBytes = fileData.length
>     let ui8Data = new Uint8Array(nBytes)
>     for (var i = 0; i < nBytes; i++) {
>       ui8Data[i] = fileData.charCodeAt(i) & 0xff
>     }