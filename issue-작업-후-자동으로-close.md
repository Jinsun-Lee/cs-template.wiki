### 작업 순서
1. 해야 할 작업 이슈로 생성
2. 브랜치 만들어서 작업 진행
3. pull request
4. 작업 완료 후 브랜치 삭제

</br>
</br>
</br>



### 1. 해야 할 작업 이슈로 생성
![image](https://github.com/user-attachments/assets/fa25337f-1a84-4535-bbde-c7b94bab7f61)
![image](https://github.com/user-attachments/assets/4fec6a2d-485d-4887-8690-1d9e2499897f)
![image](https://github.com/user-attachments/assets/1de5dadf-402a-4303-ac50-4638a2ae7d58)

</br>
</br>
</br>



### 2. 브랜치 만들어서 작업 진행

2.1. 분기할 브랜치로 이동(master가 브랜치 이름)
```
git checkout master
git pull origin master
```

2.2. 이슈 내용으로 브랜치 생성(다 소문자, -로 구분)
`git branch 태그/번호-내용`
```
git branch feat/2-gui
```

2.3. 생성한 브랜치로 이동
```
git checkout feat/2-gui
```

2.4. 작업 내용 커밋

2.5. 작업이 끝나면 `git push origin 브랜치`
```
git push origin feat/2-gui
```

</br>
</br>
</br>



### 3. pull request

3.1. push하고 깃허브 사이트에서 새로고침 눌러서 Compare & Pull request 클릭 ![image](https://github.com/user-attachments/assets/0109db47-faf6-4a2f-bb33-8f3a77518b3d)  

위처럼 안 뜨면 아래처럼 확인할 것  
<img width="686" alt="image" src="https://github.com/user-attachments/assets/282ce8a4-5e85-4371-8b11-90f99bb6a6d2">
</br>

3.2. 내용을 작성
![image](https://github.com/user-attachments/assets/60ce4911-cf25-4803-82a4-cc460d395fcd)
</br>

3.3 브랜치 병합   
<img width="996" alt="image" src="https://github.com/user-attachments/assets/93305ed6-50b7-43ee-b0fd-c75ca7e69b11">  
<img width="556" alt="image" src="https://github.com/user-attachments/assets/8df067b5-3481-43e0-b178-a8a030754c95">  
<img width="575" alt="image" src="https://github.com/user-attachments/assets/93c7132e-8fb7-42de-8ec3-22e05560a08d">  
</br>

3.4. issue도 자동으로 close
![image](https://github.com/user-attachments/assets/d5d2c03a-8710-4940-83a8-c7ace524ad02)


</br>
</br>
</br>




### 4. 작업 완료 후 브랜치 삭제
꼭 오류 없이 merge된 것 확인하고 진행!!!
```
# 깃허브에 있는 원격 브랜치 삭제
git push origin --delete feat/2-gui
    
# 내 컴퓨터에 있는 로컬 브랜치 삭제
git branch -d feat/2-gui
```

</br>
</br>
</br>


