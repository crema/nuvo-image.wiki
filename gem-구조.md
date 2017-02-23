### `NuvoImage` module, `nuvo_image` executable binary

```
┌─────────────────┐   json               ┌────────────────────┐
│ NuvoImage(ruby) │ <------> stdin/stdout│ nuvo_image(binary) │
└─────────────────┘                      └────────────────────┘
```

- NuvoImage 모듈에서 nuvo_image 프로세스를 띄워서 json 포맷을 기반으로 서로 통신하는 구조로 되어 있음. 프로세스에 입력하고 출력을 얻는 것은 stdin/stdout을 통해서 하고 있음.
- nuvo_image 실행 파일을 라이브러리로 만들어서 Ruby쪽에서 바로 사용하지 않는 이유는 메모리 누수를 원천적으로 막기 위해서임.
- nuvo_image 프로세스 띄우는 코드는 아래 참조
```ruby
# process.rb
    def initialize
      nuvo_image_process = File.join(File.dirname(__FILE__), '/../../ext/nuvo_image/bin/nuvo_image')
      library_path = File.join(File.dirname(__FILE__), '../../ext/nuvo_image/external/lib/opencv-3.2.0/lib')

      env = if RUBY_PLATFORM.include?('darwin')
              {'DYLD_FALLBACK_LIBRARY_PATH' => library_path}
            else
              {'LD_LIBRARY_PATH' => library_path}
            end
      @stdin, @stdout, @thread = Open3.popen2(env, nuvo_image_process)
    end
```

### json 기반 메세지 예

```
입력: {}
출력: {"error":"invalid: process"}
```
```
입력: {"process":"read","from": "/Users/csjune/Projects/nuvo-image/spec/images/todd.gif"}
출력: {"flatten":"none","frames":21,"from":"\/Users\/csjune\/Projects\/nuvo-image\/spec\/images\/todd.gif","height":240,"process":"read","size":472973,"to":"temp-0","width":320}
```