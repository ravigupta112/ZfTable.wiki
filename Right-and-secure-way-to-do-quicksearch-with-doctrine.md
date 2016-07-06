Little example how to do quicksearch  with doctrine
```php
protected function initFilters($query)
    {
        if ($value = $this->getParamAdapter()->getQuickSearch()) {
            $query->where("q.question LIKE :search ")
                  ->setParameter('search', '%' . $value . '%');
        }
    }
```