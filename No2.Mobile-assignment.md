### We are already have the Login page before, so I just put the news part:
# The main code:
## The Layout:
### Using a Spinner here to shows the select of types of news, and shows the news at the under`s TextView part.
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scrollbars="vertical">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical"
            android:paddingRight="12dp">
            <Spinner
                android:layout_width="match_parent"
                android:layout_height="50dp"
                android:id="@+id/channel"
                android:gravity="center">
            </Spinner>
            <TextView
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:id="@+id/news"/>
        </LinearLayout>
    </ScrollView>
</LinearLayout>

## The Main Java Part:
//Input 

import android.os.AsyncTask;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;

import android.view.View;
import android.widget.AdapterView;
import android.widget.SimpleAdapter;
import android.widget.Spinner;
import android.widget.TextView;
import android.widget.Toast;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.io.BufferedReader;
import java.io.InputStream;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
public class Java extends AppCompatActivity{
    private Spinner channel;
    private TextView show;
    private SimpleAdapter sa;
    private List<Map<String,String>> channelList;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.layout);
        channel = (Spinner) findViewById(R.id.channel);
        show = (TextView) findViewById(R.id.news);
        channelList = new ArrayList<>();
        sa = new SimpleAdapter(this,channelList,
                android.R.layout.simple_list_item_1,
                new String[]{"name"},new int[]{android.R.id.text1});
        channel.setAdapter(sa);
        String httpUrl = UrlUtil.channelUrl;
        new GetNewsChannel().execute(httpUrl);
        //Spinner
        channel.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                Map map = channelList.get(position);
                String channelName = (String) map.get("name");
                String channelId = (String) map.get(channelName);
                String[] strings = new String[]{channelId,channelName};
                new GetNews().execute(strings);
            }
            @Override
            public void onNothingSelected(AdapterView parent) {
            }
        });
    }
    //Get the news  

    private class GetNewsChannel extends AsyncTask<String,Void,String> {
        @Override
        protected void onPreExecute() {
            super.onPreExecute();
        }
        @Override
        protected String doInBackground(String... strings) {
            return HttpUtil.HttpGet(strings[0]);
        }
        //UI 

        @Override
        protected void onPostExecute(String s) {
            super.onPostExecute(s);
            if(s.equals("")){
                Toast.makeText(getBaseContext(),"没有数据",Toast.LENGTH_SHORT).show();
                return;
            }
            try {
                JSONObject obj = new JSONObject(s);
                JSONObject body = obj.getJSONObject("showapi_res_body");
                JSONArray ja=body.getJSONArray("channelList");
                for(int i = 0;i<ja.length();i++){
                    JSONObject channelObj=(JSONObject) ja.get(i);
                    String id=channelObj.getString("channelId");
                    String name=channelObj.getString("name");
                    Map map=new HashMap();
                    map.put("name",name);
                    map.put(name,id);
                    channelList.add(map);
                }
                sa.notifyDataSetChanged();
            } catch (JSONException e) {
                e.printStackTrace();
            }
        }
    }
    //Get News 

    private class GetNews extends AsyncTask<String,Void,String>{
        @Override
        protected String doInBackground(String... params) {
            String httpUrl=UrlUtil.newsUrl;
            String httpArg = "channelId="+params[0]+"&" +
                    "channelName="+params[1]+"&" +
                    "title=&" +
                    "page=1&" +
                    "needContent=1&"+
                    "needHtml=1";
            String jsonResult = httpUrl + "?" + httpArg;
            return HttpUtil.HttpGet(jsonResult);
        }
        @Override
        protected void onPostExecute(String s) {
            super.onPostExecute(s);
            if(s.equals("")){
                show.setText("没有数据或无网络连接");
            }else {
                jsonHandle(s);
            }
        }
    }
    //Json  

    public void jsonHandle(String s){
        InputStream is ;
        BufferedReader reader = null;
        StringBuilder sbd = new StringBuilder();
        try {
            JSONObject obj = new JSONObject(s);
            JSONObject body = obj.getJSONObject("showapi_res_body");
            JSONObject body2 = body.getJSONObject("pagebean");
            JSONArray ja = body2.getJSONArray("contentlist");
            for(int i = 0;i<ja.length();i++){
                JSONObject newsObj = (JSONObject) ja.get(i);
                String news1=newsObj.getString("content");
                sbd.append(news1);
                sbd.append("\t\n");
            }
        } catch (JSONException e) {
            e.printStackTrace();
        }
        show.setText(sbd.toString());
    }


}

## Then are the utility classes:
## HttpUtil.java

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.URL;
public class HttpUtil {
    public static String HttpGet(String strings) {
        HttpURLConnection connection = null;
        InputStream is = null;
        StringBuilder sbd = new StringBuilder();
        BufferedReader reader = null;
        try {
            URL url = new URL(strings);
            connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("GET");
            // add apikey to HTTP header
            connection.setRequestProperty("apikey","c69b55e1dec5de9ed663d3cdad8f08b2");
            connection.setConnectTimeout(5*1000);
            connection.setReadTimeout(5*1000);
            connection.connect();
            if(connection.getResponseCode()==200){
                is=connection.getInputStream();
                reader = new BufferedReader(new InputStreamReader(is, "UTF-8"));
                String strRead = null;
                while ((strRead=reader.readLine())!=null){
                    sbd.append(strRead);
                    sbd.append("\r\n");
                }
            }
        } catch (MalformedURLException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if(is!=null){
                try {
                    reader.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            if(connection!=null){
                connection.disconnect();
            }
        }
        return sbd.toString();
    }

}

## UrlUtil.java
public class UrlUtil {
        public static String channelUrl="http://apis.baidu.com/showapi_open_bus/channel_news/channel_news";
        public static String newsUrl="http://apis.baidu.com/showapi_open_bus/channel_news/search_news";

        }
## The result:


(The Api was from a CHINESE news webside, so they are all Chinese... because its more easier for me to use api in Chinese )

We can check the news here:


![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/a2%201.png)

And in there, we can select the different of new:

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/a2%202.png)

To choose one of that, Then we can get the news that we just choode before.

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/a2%203.png)

