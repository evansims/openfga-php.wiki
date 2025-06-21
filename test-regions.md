

<p><br /></p>

## Full file

```php
<?php

declare(strict_types=1);

// example:writing
use function OpenFGA\{tuple, tuples, writes};

// Create some sample tuples
$tuplesToWrite = tuples(
    tuple('user:anne', 'reader', 'document:budget'),
    tuple('user:bob', 'editor', 'document:budget'),
    tuple('user:charlie', 'viewer', 'document:report'),
    // ... imagine 1000 more tuples
);
// end-example:writing

// example:benchmarking
// Sequential: ~10 seconds for 1000 tuples
$startTime = microtime(true);
$result = writes(
    $client,
    $storeId,
    $modelId,
    writes: $tuplesToWrite,
    maxParallelRequests: 1,
);
$sequentialTime = microtime(true) - $startTime;

// Parallel: ~2 seconds for 1000 tuples (5x faster!)
$startTime = microtime(true);
$result = writes(
    $client,
    $storeId,
    $modelId,
    writes: $tuplesToWrite,
    maxParallelRequests: 10,
);
$parallelTime = microtime(true) - $startTime;

echo "Sequential time: " . round($sequentialTime, 2) . " seconds\n";
echo "Parallel time: " . round($parallelTime, 2) . " seconds\n";
echo "Speed improvement: " . round($sequentialTime / $parallelTime, 1) . "x faster!\n";
// end-example:benchmarking```


<p><br /></p>

## Writing region only

<!-- ERROR: Snippet file not found: examples/snippets/test-regions.php#writing -->
```php
// Snippet file not found: test-regions.php#writing
```


<p><br /></p>

## Benchmarking region only

<!-- ERROR: Snippet file not found: examples/snippets/test-regions.php#benchmarking -->
```php
// Snippet file not found: test-regions.php#benchmarking
```


<p><br /></p>

## Writing region - first line only

<!-- ERROR: Snippet file not found: examples/snippets/test-regions.php#writing -->
```php
// Snippet file not found: test-regions.php#writing
```


<p><br /></p>

## Benchmarking region - lines 2-5

<!-- ERROR: Snippet file not found: examples/snippets/test-regions.php#benchmarking -->
```php
// Snippet file not found: test-regions.php#benchmarking
```


<p><br /></p>

## Full file with line range 5-10

