The `Pair` type provides a parallel binary `map` method. Two possible implementations are listed below.

### Using futures

The approach that uses `Future`s (actually `CompletableFuture`s) is clearer in defining the merge operation on the left and right results, but it requires to handle the `CompletionException`. When an exception is thrown by one of the mappers, it has to be retrieved as the cause of the `CompletionException` and then rethrown. The cause exception cannot be simply casted to `RuntimeException` because it could be of `Error` type, or some checked exception thrown using an unchecked cast.

    private final L left;
    private final R right;

    public <LT, RT> Pair<LT, RT> map(Function<? super L, ? extends LT> leftMapper, Function<? super R, ? extends RT> rightMapper) {
        final CompletableFuture<LT> futureLeft = CompletableFuture.supplyAsync(() -> leftMapper.apply(left));
        final CompletableFuture<RT> futureRight = CompletableFuture.supplyAsync(() -> rightMapper.apply(right));
        try {
            return futureLeft.thenCombine(futureRight, Pair::new).join();
        } catch (CompletionException exception) {
            return throwUnchecked(exception.getCause());
        }
    }

    @SuppressWarnings("unchecked")
    private static <T, X extends Throwable> T throwUnchecked(Throwable exception) throws X {
        throw (X) exception;
    }

### Using streams

`Stream`s provide parallelism in a simple format, but some more attention must be payed when merging the results. To put the evaluated result on the correct side of the pair, they are returned already inside a pair, with the other side contaning a null reference used as a flag.

    private final L left;
    private final R right;

    public <LT, RT> Pair<LT, RT> map(Function<? super L, ? extends LT> leftMapper, Function<? super R, ? extends RT> rightMapper) {
        final Supplier<Pair<LT, RT>> leftProjection = () -> new Pair<>(leftMapper.apply(left), null);
        final Supplier<Pair<LT, RT>> rightProjection = () -> new Pair<>(null, rightMapper.apply(right));
        return Stream.of(leftProjection, rightProjection).parallel().map(Supplier::get).reduce(Pair::merge).get();
    }

    private static <L, R> Pair<L, R> merge(Pair<L, R> former, Pair<L, R> latter) {
        return former.left != null || latter.right != null ? new Pair<>(former.left, latter.right) : new Pair<>(latter.left, former.right);
    }

The two implementations have similar performances, introducing the same amount of overhead. The second one was chosen because more concise than the previous, avoiding the explicit exception handling.