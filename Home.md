Ссылки по системам нотификации, фидам и тд!  https://github.com/tschellenbach/stream-framework  https://hashnode.com/post/architecture-how-to-build-a-notification-system-similar-to-facebook-cioms9pud0094mz532hcjzuqd

TODO: Изучить реализацию фильтров https://github.com/balena-io-modules/rendition/tree/master/src/components/Filters

Septic API for inspiration: https://stepic.org/api/docs/

anytask https://github.com/znick/anytask

look for some inspiration here https://github.com/edx-solutions

Если делать единую авторизацию, начать отсюда https://en.wikipedia.org/wiki/Central_Authentication_Service

Может быть очень полезно в ближайшем будущем. https://simpleisbetterthancomplex.com/tutorial/2016/11/22/django-multiple-file-upload-using-ajax.html


Запрос на синхронизацию `first_submission_at`:

```sql
WITH s AS (
    select 
    min(a.created) as first_comment_at, 
    a.student_assignment_id, 
    a.author_id 
    from learning_assignmentcomment a 
    group by a.student_assignment_id, a.author_id
)
UPDATE learning_studentassignment l
SET first_submission_at=s.first_comment_at
FROM s
WHERE l.id=s.student_assignment_id AND l.student_id = s.author_id;
```