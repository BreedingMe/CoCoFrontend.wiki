프로젝트를 진행 중에, `return null`을 사용하지 말고, `return Optional.empty()`를 사용해보라는 튜터님의 피드백을 받았다.

### 기존

| Member.java
``` java
public Post findPost(Long postId) {
        if (postId <= 0) {
            return null;
        }
        for (Post post : posts) {
            if (post.getId() == postId) {
                return post;
            }
        }
        return null;
    }
```
- Member에 저장되어 있는 Posts에서 특정(postId) Post를 찾는 메소드이다.
- 매개변수로 넘어오는 postId가 유효하지 않으면 `null`을 반환한다.

<br>

| PostService.java
``` java
Post findPost = member.findPost(postId);
if (findPost == null) {
    return new ResponseEntity<>(
            PostUpdateResponseDto.builder()
                    .status(StatusMessage.BAD_REQUEST)
                    .build(),
            HttpStatus.valueOf(StatusCode.BAD_REQUEST)
    );
}
```
- findPost()를 통해 Post를 찾아오고, null체크를 해준다.

----
### 변경

| Member.java
``` java
public Optional<Post> findPost(Long postId) {
        if (postId <= 0) {
            return Optional.empty();
        }
        for (Post post : posts) {
            if (post.getId() == postId) {
                return Optional.ofNullable(post);
            }
        }
        return Optional.empty();
    }
```
- 기존에 null로 반환했던 부분을 Optional.empty()로 변경했다.
- 반환형도 Optional로 감싼 형태로 변경했다. `Optional<Post>`
- Optional로 감싸서 반환한다.

<br>

| PostService.java
``` java
Optional<Post> postOptional = member.findPost(postId);
if (postOptional.isEmpty()) {
    return new ResponseEntity<>(
            PostUpdateResponseDto.builder().status(StatusMessage.BAD_REQUEST).build(),
            HttpStatus.valueOf(StatusCode.BAD_REQUEST)
    );
}
Post findPost = postOptional.get();
```
- Optional로 감싼 객체를 null 체크 후, 이상없으면 get()메소드로 Post를 꺼낸다.

> Optional 사용으로 객체가 null이 반환될 때 발생할 수 있는 NullPointerException을 방지할 수 있게 되었다.