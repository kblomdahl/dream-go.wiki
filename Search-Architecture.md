# Search Architecture

## `SearchLoop<Q>`

```rust
pub trait QueueItem {
    type Output;
}

pub trait Queue<T: QueueItem> {
    fn try_enqueue(&mut self, item: T) -> Result<(), ()>;
    fn try_recv(&mut self) -> Result<(T, T::Output), ()>;
}

pub struct SearchLoop<Q: Queue> {
    queue: Q,
    root: SearchTree
}

impl<Q: Queue> SearchLoop<Q> {
    fn loop(&mut self) {
        for {
            while let Ok((item, result)) = self.queue.try_recv() {
                self.root.insert(item, result);
            }

            let item = self.root.probe();
            match self.queue.try_enqueue(item) {
                Ok(()) => (),
                Err(_) => { self.root.undo(item) }
            }
        }
    }
}
```

Where `n` worker threads are responsible for running the `loop` function. The queue needs to be **mpmc** (multi-producer multi-consumer) and atomic to avoid high lock contention, for example [crossbeam-channel](https://crates.io/crates/crossbeam-channel). The `enqueue` channel should be bounded to `k · batch_size where k > 1` and `try_recv` should be unbounded.