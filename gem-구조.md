```
┌─────────────────┐   json               ┌───────────────────────────┐
│ NuvoImage(ruby) │ <------> stdin/stdout│ nuvo_image(native binary) │
└─────────────────┘                      └───────────────────────────┘
```

- NuvoImage 모듈에서 nuvo_image 프로세스를 띄워서 json 포맷을 기반으로 서로 통신하는 구조로 되어 있음.
- 프로세스에 입력하고 출력을 얻는 것은 stdin/stdout을 통해서 하고 있음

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
