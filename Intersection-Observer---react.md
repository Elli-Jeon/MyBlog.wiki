```javascript
  useEffect(() => {
    let observer;

    if(lazyTarget.current){ 
      observer = new IntersectionObserver((entries)=>{
        entries.forEach((entry)=>{
          if(entry.isIntersecting){ // intersecting 되어 있으면
            // 1. 화면에서 나갈 때, 다시 발생안시키기 위해 2. element가 들어가야해서 .target         
            observer.unobserve(entry.target) 
            getRepImage(repImageName.current)
            getProfileImage(profileImageName.current)
            setTimeout(() => setIsView(true), 1000);
          }
        })
      },{ threshold : 0.3 })
       
      observer.observe(lazyTarget.current)  // 요게 1번작업 등록부터
    } 
    return () => observer && observer.disconnect();  // clean up
  }, [lazyTarget, isView]);


```