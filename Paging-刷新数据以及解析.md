## Paging

### 刷新数据以及解析

从刷新讲起

#### 流程

`Paging`的确很好用，省了很多步骤，但跟以往简单的刷新不同的是，`Paging`比较麻烦，不能直接清空`Adapter`里面的数据了和直接请求第一页的数据。以前清除列表，再重新请求第一页数据就可以了。那么`Paging`如何刷新呢？大致上也和以前用法一样，无外乎就是清除数据并加载新数据

##### 清除`Adapter`里面的数据

`submitList()`通过传入`null`值，如下源码：

```java
public void submitList(final PagedList<T> pagedList) {
    ...

    // incrementing generation means any currently-running diffs are discarded when they finish
    final int runGeneration = ++mMaxScheduledGeneration;

    if (pagedList == null) {
        int removedCount = getItemCount();
        if (mPagedList != null) {
            mPagedList.removeWeakCallback(mPagedListCallback);
            mPagedList = null;
        } else if (mSnapshot != null) {
            mSnapshot = null;
        }
        // dispatch update callback after updating mPagedList/mSnapshot
        mUpdateCallback.onRemoved(0, removedCount);
        if (mListener != null) {
            mListener.onCurrentListChanged(null);
        }
        return;
    }

    ...
}
```

也就是在传入值为null的情况下，最终会执行

```java
mUpdateCallback.onRemoved(0, removedCount);
```

ListUpdateCallback是一个接口，其实现类如下：

```java
/**
 * ListUpdateCallback that dispatches update events to the given adapter.
 *
 * @see DiffUtil.DiffResult#dispatchUpdatesTo(RecyclerView.Adapter)
 */
public final class AdapterListUpdateCallback implements ListUpdateCallback {
    @NonNull
    private final RecyclerView.Adapter mAdapter;

    /**
     * Creates an AdapterListUpdateCallback that will dispatch update events to the given adapter.
     *
     * @param adapter The Adapter to send updates to.
     */
    public AdapterListUpdateCallback(@NonNull RecyclerView.Adapter adapter) {
        mAdapter = adapter;
    }

    /** {@inheritDoc} */
    @Override
    public void onInserted(int position, int count) {
        mAdapter.notifyItemRangeInserted(position, count);
    }

    /** {@inheritDoc} */
    @Override
    public void onRemoved(int position, int count) {
        mAdapter.notifyItemRangeRemoved(position, count);
    }

    /** {@inheritDoc} */
    @Override
    public void onMoved(int fromPosition, int toPosition) {
        mAdapter.notifyItemMoved(fromPosition, toPosition);
    }

    /** {@inheritDoc} */
    @Override
    public void onChanged(int position, int count, Object payload) {
        mAdapter.notifyItemRangeChanged(position, count, payload);
    }
}
```

也就是`onRemoved(0, removedCount)`还是调用了`RecyclerView.Adapter`的`notifyItemRangeRemoved()`，因此，如果在`submitList()`传入`null`值，最终会让Adapter移除从位置0开始的`getItemCount()`个数据，即删除全部数据

##### 请求第一页的数据

那么还有一个问题，就是加载第一页数据。Paging并没有根据页数请求数据的方法。即使接口是有提供这个方法，那么只能看`DataSource`的`loadInitial()`是在什么情况下被调用的了

在本项目中，`DataSource`继承自`PageKeyedDataSource`，查看在该类中`loadInitial()`被调用情况

```java
@Override
final void dispatchLoadInitial(@Nullable Key key, int initialLoadSize, int pageSize,
                               boolean enablePlaceholders, @NonNull Executor mainThreadExecutor,
                               @NonNull PageResult.Receiver<Value> receiver) {
    LoadInitialCallbackImpl<Key, Value> callback =
        new LoadInitialCallbackImpl<>(this, enablePlaceholders, receiver);
    loadInitial(new LoadInitialParams<Key>(initialLoadSize, enablePlaceholders), callback);

    // If initialLoad's callback is not called within the body, we force any following calls
    // to post to the UI thread. This constructor may be run on a background thread, but
    // after constructor, mutation must happen on UI thread.
    callback.mCallbackHelper.setPostExecutor(mainThreadExecutor);
}
```

在`PageKeyedDataSource`中只被调用一次，即`dispatchLoadInitial()`，`dispatchLoadInitial()`又是在`ContiguousPagedList`中的构造方法中被调用，即创建`ContiguousPagedList`时就开始请求第一页的数据

```java
ContiguousPagedList(
    @NonNull ContiguousDataSource<K, V> dataSource,
    @NonNull Executor mainThreadExecutor,
    @NonNull Executor backgroundThreadExecutor,
    @Nullable BoundaryCallback<V> boundaryCallback,
    @NonNull Config config,
    final @Nullable K key,
    int lastLoad) {
    super(new PagedStorage<V>(), mainThreadExecutor, backgroundThreadExecutor,
          boundaryCallback, config);
    mDataSource = dataSource;
    mLastLoad = lastLoad;

    if (mDataSource.isInvalid()) {
        detach();
    } else {
        mDataSource.dispatchLoadInitial(key,
                                        mConfig.initialLoadSizeHint,
                                        mConfig.pageSize,
                                        mConfig.enablePlaceholders,
                                        mMainThreadExecutor,
                                        mReceiver);
    }
}
```

继续循着调用链往上找，就能看到是在`PagedList`的`create()`中开始去创建`ContiguousPagedList`实例

```java
@NonNull
private static <K, T> PagedList<T> create(@NonNull DataSource<K, T> dataSource,
        @NonNull Executor notifyExecutor,
        @NonNull Executor fetchExecutor,
        @Nullable BoundaryCallback<T> boundaryCallback,
        @NonNull Config config,
        @Nullable K key) {
    if (dataSource.isContiguous() || !config.enablePlaceholders) {
        int lastLoad = ContiguousPagedList.LAST_LOAD_UNSPECIFIED;
        if (!dataSource.isContiguous()) {
            //noinspection unchecked
            dataSource = (DataSource<K, T>) ((PositionalDataSource<T>) dataSource)
                .wrapAsContiguousWithoutPlaceholders();
            if (key != null) {
                lastLoad = (int) key;
            }
        }
        ContiguousDataSource<K, T> contigDataSource = (ContiguousDataSource<K, T>) dataSource;
        return new ContiguousPagedList<>(contigDataSource,
                                         notifyExecutor,
                                         fetchExecutor,
                                         boundaryCallback,
                                         config,
                                         key,
                                         lastLoad);
    } else {
        return new TiledPagedList<>((PositionalDataSource<T>) dataSource,
                                    notifyExecutor,
                                    fetchExecutor,
                                    boundaryCallback,
                                    config,
                                    (key != null) ? (Integer) key : 0);
    }
}
```

在代码中有两个条件，就能去创建`ContiguousPagedList`实例了

```java
if (dataSource.isContiguous() || !config.enablePlaceholders) {
    
    return new ContiguousPagedList<>(contigDataSource,
                                     notifyExecutor,
                                     fetchExecutor,
                                     boundaryCallback,
                                     config,
                                     key,
                                     lastLoad);
}
```

`isContiguous()`在`DataSource`是抽象方法。看下`DataSource`的`Hierarchy`，如图：

![image](https://ws1.sinaimg.cn/large/e60a8256gy1fwjfs1otmdj20do0750t4.jpg)

`isContiguous()`从字面上判断就是“是否为连续的”，而且在`ContiguousDataSource`类中就已经实现，他是永远返回`true`的

```java
@Override
boolean isContiguous() {
    return true;
}
```

走到这一步就已经可以判断可以往下执行了，因为是`或`关系，一个为`true`就可以了，但是另一个条件：`!config.enablePlaceholders`，在创建`GankDataViewModel`实例中就已经通过`setEnablePlaceholders(false)`决定好了，它的值是`false`：

```java
public GankDataViewModel() {
    init();
}

private void init() {
    mExecutor = Executors.newFixedThreadPool(3);
    mFactory = new GankDataSourceFactory();
    mPagedListConfig = (new PagedList.Config.Builder())
        .setEnablePlaceholders(false)//配置是否启动PlaceHolders
        .setInitialLoadSizeHint(20)//初始化加载的数量
        .setPageSize(10)//配置分页加载的数量
        .build();
    ...
}
```

回到之前所讲的`PagedList`的`create()`这一步。create()是在PagedList的build()方法中调用，PagedList采用建造者模式，创建一个`PagedList`实例，`PagedList`也是一个集合类。此时重心转移到了`PagedList`初始化的时机上面。继续跟进，如下：

```java
//LivePagedListBuilder类
@AnyThread
@NonNull
private static <Key, Value> LiveData<PagedList<Value>> create(
    @Nullable final Key initialLoadKey,
    @NonNull final PagedList.Config config,
    @Nullable final PagedList.BoundaryCallback boundaryCallback,
    @NonNull final DataSource.Factory<Key, Value> dataSourceFactory,
    @NonNull final Executor notifyExecutor,
    @NonNull final Executor fetchExecutor) {
    return new ComputableLiveData<PagedList<Value>>(fetchExecutor) {
        @Nullable
        private PagedList<Value> mList;
        @Nullable
        private DataSource<Key, Value> mDataSource;

        private final DataSource.InvalidatedCallback mCallback =
            new DataSource.InvalidatedCallback() {
            @Override
            public void onInvalidated() {
                invalidate();
            }
        };

        @Override
        protected PagedList<Value> compute() {
            @Nullable Key initializeKey = initialLoadKey;
            if (mList != null) {
                //noinspection unchecked
                initializeKey = (Key) mList.getLastKey();
            }

            do {
                if (mDataSource != null) {
                    mDataSource.removeInvalidatedCallback(mCallback);
                }

                mDataSource = dataSourceFactory.create();
                mDataSource.addInvalidatedCallback(mCallback);

                mList = new PagedList.Builder<>(mDataSource, config)
                    .setNotifyExecutor(notifyExecutor)
                    .setFetchExecutor(fetchExecutor)
                    .setBoundaryCallback(boundaryCallback)
                    .setInitialKey(initializeKey)
                    .build();
            } while (mList.isDetached());
            return mList;
        }
    }.getLiveData();
}
```

嗯，是创建了`LiveData`对象，但是什么时候调用`compute()`呢？毕竟是在这个方法中去创建`PagedList`，进而去调用`loadInitial()`请求数据

在`LivePagedListBuilder.create()`实际返回的是一个`ComputableLiveData`对象，这个类并不是`LiveData`的子类，而是内部有一个成员变量是`LiveData`类型的

```java
public abstract class ComputableLiveData<T> {
    ...
    private final Executor mExecutor;
    private final LiveData<T> mLiveData;
    
    /**
     * Creates a computable live data that computes values on the arch IO thread executor.
     */
    @SuppressWarnings("WeakerAccess")
    public ComputableLiveData() {
        this(ArchTaskExecutor.getIOThreadExecutor());
    }

    /**
     *
     * Creates a computable live data that computes values on the specified executor.
     *
     * @param executor Executor that is used to compute new LiveData values.
     */
    @SuppressWarnings("WeakerAccess")
    public ComputableLiveData(@NonNull Executor executor) {
        mExecutor = executor;
        mLiveData = new LiveData<T>() {
            @Override
            protected void onActive() {
                mExecutor.execute(mRefreshRunnable);
            }
        };
    }
    
    @VisibleForTesting
    final Runnable mRefreshRunnable = new Runnable() {
        @WorkerThread
        @Override
        public void run() {
            boolean computed;
            do {
                computed = false;
                // compute can happen only in 1 thread but no reason to lock others.
                if (mComputing.compareAndSet(false, true)) {
                    // as long as it is invalid, keep computing.
                    try {
                        T value = null;
                        while (mInvalid.compareAndSet(true, false)) {
                            computed = true;
                            value = compute();
                        }
                        if (computed) {
                            mLiveData.postValue(value);
                        }
                    } finally {
                        // release compute lock
                        mComputing.set(false);
                    }
                }
                // check invalid after releasing compute lock to avoid the following scenario.
                // Thread A runs compute()
                // Thread A checks invalid, it is false
                // Main thread sets invalid to true
                // Thread B runs, fails to acquire compute lock and skips
                // Thread A releases compute lock
                // We've left invalid in set state. The check below recovers.
            } while (computed && mInvalid.get());
        }
    };
    ... 
}
```

在初始化`ComputableLiveData`时也会创建`LiveData`对象，并重写了`onActive()`，使其在`active`状态下执行`mRefreshRunnable`任务，从而调用`compute()`和发出事件`postValue()`，这个事件在这里可以认为是刷新数据

已经创建了`ComputableLiveData`，也知道`ComputableLiveData`什么时候会去调用`compute()`去创建`PagedList`了，那么是谁调用`LivePagedListBuilder.create()`？是由同类的`build()`方法调用

```java
@NonNull
public LiveData<PagedList<Value>> build() {
    return create(mInitialLoadKey, mConfig, mBoundaryCallback, mDataSourceFactory,
            ArchTaskExecutor.getMainThreadExecutor(), mFetchExecutor);
}
```

此时，答案终于明显了，在自定义`ViewModel（GankDataViewModel）`中的构造方法中也创建了LiveData对象监听列表数据变化，并`submitList`到`Adapter`中

```java
//GankDataViewModel
public GankDataViewModel() {
    init();
}

private void init() {
    ...

    mPagedListLiveData = (new LivePagedListBuilder(mFactory, mPagedListConfig))
        .setFetchExecutor(mExecutor)
        .build();
}
```

#### 梳理

感觉逆着调用链去找好像漏了点，在此梳理下。不过为了防止重复，会简略很多

项目中通过`LiveData`监听数据变化，而`LiveData`是在`ViewModel`中创建的，这时候就需要创建`ViewModel`了，当然在`Activity/Fragment`中用来监听的`LiveData`和发送通知的`LiveData`需要是同一个

在创建`ViewModel`时，也会创建`PagedList.Config`对象和`LiveData<PagedList<>>`对象。创建`LiveData<PagedList<>>`是通过`LivePagedListBuilder`对象来得到的。通过链式调用执行到`build()`后，就返回`LiveData<PagedList<>>`对象了

```java
//自定义ViewModel
mPagedListLiveData = (new LivePagedListBuilder(mFactory, mPagedListConfig))
        .setFetchExecutor(mExecutor)
        .build();

//LivePagedListBuilder类
@NonNull
public LiveData<PagedList<Value>> build() {
    return create(mInitialLoadKey, mConfig, mBoundaryCallback, mDataSourceFactory,
                  ArchTaskExecutor.getMainThreadExecutor(), mFetchExecutor);
}
```

`build()`调用了其`create()`方法，该方法返回`ComputableLiveData<PagedList<>>`对象，并且在这个对象中，通过调用`compute()`就通过传入的`dataSourceFactory`调用重写的`create()`创建`DataSource`，及创建了`PagedList`对象

`ComputableLiveData`对象在创建时就会在传入的`Activity`等生命周期对象处理`active`状态下就会去调用`compute()`，由此创建了`PagedList`对象，当然返回的是`PagedList`子类`ContiguousPagedList`的实例，在其构造器中，将会调用此前创建的`DataSource`的`dispatchLoadInitial()`，进而调用`loadInitial()`，开始请求第一页的数据（`PageKeyedDataSource`）

#### 总结

已经知道什么时候Paging去请求新数据了，那么如何刷新呢？重新创建LiveData<PagedList<>>就可以了

```java
public LiveData<PagedList<FuliDataBean.ResultsBean>> getRefreshLiveData(){
    mPagedListLiveData = (new LivePagedListBuilder(mFactory, mPagedListConfig))
        .setFetchExecutor(mExecutor)
        .build();
    return mPagedListLiveData;
}
```

当然还有其他事情要做好

```java
//MainActivity
private void loadData() {
    mGankFuliDataViewModel = GankRepository.getGankFuliDataViewModel(this);
    mGankFuliDataViewModel.getGankFuliLiveData().observe(this, new Observer<PagedList<FuliDataBean.ResultsBean>>() {
        @Override
        public void onChanged(@Nullable PagedList<FuliDataBean.ResultsBean> resultsBeans) {

            mRefreshLayout.setRefreshing(false);
            mAdapter.submitList(resultsBeans);
            LogUtils.e("ExerciseClient_net",mAdapter.getItemCount()+"");
        }
    });
}

@Override
public void onRefresh() {
    mAdapter.submitList(null);
    mGankFuliDataViewModel.getRefreshLiveData().observe(this, new Observer<PagedList<FuliDataBean.ResultsBean>>() {
        @Override
        public void onChanged(@Nullable PagedList<FuliDataBean.ResultsBean> listBeans) {
            mRefreshLayout.setRefreshing(false);
            mAdapter.submitList(listBeans);
        }
    });
}

//GankDataViewModel
public LiveData<PagedList<FuliDataBean.ResultsBean>> getGankFuliLiveData() {
    return mPagedListLiveData;
}

public LiveData<PagedList<FuliDataBean.ResultsBean>> getRefreshLiveData(){
    mPagedListLiveData = (new LivePagedListBuilder(mFactory, mPagedListConfig))
        .setFetchExecutor(mExecutor)
        .build();
    return mPagedListLiveData;
}
```

注意：最好用同一个LiveData变量去引用