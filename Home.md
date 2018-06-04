Welcome to the vue-upload wiki!

拼接bounary
`var boundary=Math.random().toString().substr(2);`
                      `xml.setRequestHeader("content-type",`
                                  `"multipart/form-data; boundary=" + boundary);`
                      `for(var key in args[0].data){`
                        `multipart += "--" + boundary`
                                   `+ "\r\nContent-Disposition: form-data; name=\"" + key + "\"; filename=\"1.jpeg\""`
                                   `// + "\r\nContent-type: application/octet-stream"`
                                   `// + "\r\nContent-type: application/octet-binary"`
                                   `+ "\r\nContent-Type: image/jpeg"`
                                   `+ "\r\n\r\n" + args[0].data[key] + "\r\n";`
                      `}`
                      `multipart += "--"+boundary+"--\r\n";`