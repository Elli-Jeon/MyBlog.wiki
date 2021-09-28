```javascript
  const lazyTarget = useRef(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries, observer) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            console.log(entry);
          }
        });
      },
      { threshold: 0.3 },
    );

    if (lazyTarget.current) {
      observer.observe(lazyTarget.current);
    }

    return () => observer && observer.disconnect();
  }, [lazyTarget]);

```