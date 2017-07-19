Welcome to the NewsViewFlliper wiki!

# 能干嘛:
这是一个类似京东快报和淘宝头条的滚动控件

## 如何使用:
* compile 'com.StephenYgz.NewsViewFlliper:1.0.0'
* `
  参考代码:
  final NewsViewFlipper newsView = (NewsViewFlipper) findViewById(R.id.viewflipper_main);

  final List<MainNewsBean> datas = new ArrayList<>();
  for (int i = 0; i < 5; i++) {
       MainNewsBean mainNewsBean = new MainNewsBean();
       mainNewsBean.setTitle("头条新闻:" + i);
       datas.add(mainNewsBean);
  }

  newsView.setOnItemClickListener(new NewsViewFlipper.OnItemClickListener() {
      @Override
      public void onClick(int position) {
          //Snackbar.make(newsView, (CharSequence) datas.get(position), Snackbar.LENGTH_SHORT).show();
      }
  });
        newsView.setAdapter(new NewsViewFlipperAdapter() {
            @Override
            public int getCount() {
                return datas.size();
            }

            @Override
            public View getView(Context context, int position) {
                View view = View.inflate(context, R.layout.activity_main_item_news, null);
                ((TextView) view.findViewById(R.id.tv_main_new)).setText(datas.get(position).getTitle());
                return view;
            }
        });`


