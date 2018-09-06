## Envio de archivo Post en Java

Ademas del main es necesario el metodo que esta en la zona inferior.


````
package test;

import java.io.DataOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.InputStream;
import java.io.StringWriter;
import java.net.URL;
import java.security.SecureRandom;
import java.security.Security;
import java.security.cert.CertificateException;
import java.security.cert.X509Certificate;
import javax.net.ssl.HostnameVerifier;
import javax.net.ssl.HttpsURLConnection;
import javax.net.ssl.SSLContext;
import javax.net.ssl.SSLSession;
import javax.net.ssl.TrustManager;
import javax.net.ssl.X509TrustManager;
import org.apache.commons.io.IOUtils;

public class TestPost {

    public static void main(String[] args) {
        
       try{
                //se selecciona el archivo
                File file = new File("UrlArchivo");
                //metodo necesario el cual esta en la parte inferior del main
                doTrustToCertificates();  
                InputStream input = new FileInputStream(file);
                //documento convertido a string
                StringWriter w = new StringWriter();
                IOUtils.copy(input, w, "ISO-8859-1");
                String archivo = w.toString(); 
                //url del web service
                HttpsURLConnection connection = (HttpsURLConnection) new URL(URL).openConnection(); 
                                   
                //parametros de envio
                connection.setDoOutput(true);
                connection.setDoInput(true);
                //metodo de envio
                connection.setRequestMethod("POST");
                connection.addRequestProperty("Content-Type", "application/xml");
                connection.addRequestProperty("rut", "Rut Empresa");
                //envio del token
                connection.addRequestProperty("Authorization","Bearer "+"Token");
                //tipo de archivo a enviar
                connection.addRequestProperty("tipo", "Tipo de archivo");
                DataOutputStream os = new DataOutputStream(connection.getOutputStream());
                os.writeBytes(archivo);
                os.close();
                 
                //respuesta del web service , este archivo es un xml el cual se debe des-marshalizar
                InputStream salida = connection.getInputStream();
                
                //archivo es tomado y se convierte a String
                StringWriter writer = new StringWriter();
                IOUtils.copy(salida, writer, "ISO-8859-1");
                String respuesta = writer.toString();
       
       } catch (FileNotFoundException ex) {
            ex.printStackTrace();
       } catch (Exception ex) {
            ex.printStackTrace();
        }
       
    }
    

````

EL siguiente metodo es necesario : 

````
static public void doTrustToCertificates() throws Exception {
        Security.addProvider(new com.sun.net.ssl.internal.ssl.Provider());
        TrustManager[] trustAllCerts = new TrustManager[]{
            new X509TrustManager() {
                public X509Certificate[] getAcceptedIssuers() {
                    return null;
                }

                public void checkServerTrusted(X509Certificate[] certs, String authType) throws CertificateException {
                    return;
                }

                public void checkClientTrusted(X509Certificate[] certs, String authType) throws CertificateException {
                    return;
                }
            }
        };
        
        

        SSLContext sc = SSLContext.getInstance("SSL");
        sc.init(null, trustAllCerts, new SecureRandom());
        HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());
        HostnameVerifier hv = new HostnameVerifier() {
            public boolean verify(String urlHostName, SSLSession session) {
                if (!urlHostName.equalsIgnoreCase(session.getPeerHost())) {
                    System.out.println("Warning: URL host '" + urlHostName + "' is different to SSLSession host '" + session.getPeerHost() + "'.");
                } else {
                    System.out.println("Certificacion Correcta");
                }
                return true;
            }
        };
        HttpsURLConnection.setDefaultHostnameVerifier(hv);
    }
    
}


````


