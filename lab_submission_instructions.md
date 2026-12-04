# Lab Submission Instructions

## Student Details and Individual Member Contributions

**Name of the team on GitHub Classroom:**
202609-EC2

**Member 1:**

| **Details**                                                                                                                           | **Completed** |
|:--------------------------------------------------------------------------------------------------------------------------------------|:------------|
| **Student ID** | 151956 |
| **Name** | Clinton Gikonyo |
| **What part of the lab did you personally<br/>contribute to (provide a link to the<br/>branch(es)), and what did you learn from it?** | 3, 4 & 5.<br/>I contributed to the Part 3 data-engineering lab by documenting the pipeline latency result and investigating the Debezium replication slot and Kafka pipeline. I learned how CDC moves PostgreSQL changes through Kafka, why inactive replication slots can retain WAL, and how to use container logs and health checks to troubleshoot services. My work is on the [lab-submission-answers branch](https://github.com/BI-course/kafka-202609-ec2/tree/lab-submission-answers). |

**Member 2:**

| **Details**                                                                                                                           | **Comment** |
|:--------------------------------------------------------------------------------------------------------------------------------------|:------------|
| **Student ID**                                                                                                                        | 150345      |
| **Name**                                                                                                                              | Collins Njuguna |
| **Modify the transformation** | Completed |
| **Write an analytical query** | Completed |

**Contribution and learning:** I added the computed `item_category` field to the transformer. It classifies known items as vegetable-, meat-, or fish-based, normalizes item names, and labels unrecognized items “Other Dishes.” I verified the value is stored in ClickHouse. I also wrote and ran a ClickHouse CLI aggregation using `GROUP BY`, `sum`, and `ORDER BY` to identify the item with the highest total quantity ordered. I learned that a computed field must be represented in both the transformer insert and ClickHouse schema, and that aggregation queries answer business questions.

Branch: [modify-transformation](https://github.com/150345/kafka-202609-ec2/tree/modify-transformation)

**Member 3:**

| **Details**                                                                                                                           | **Comment** |
|:--------------------------------------------------------------------------------------------------------------------------------------|:------------|
| **Student ID**                                                                                                                        |             |
| **Name**                                                                                                                              |             |
| **What part of the lab did you personally<br/>contribute to (provide a link to the<br/>branch(es)), and what did you learn from it?** |             |

**Member 4:**

| **Details**                                                                                                                           | **Comment** |
|:--------------------------------------------------------------------------------------------------------------------------------------|:------------|
| **Student ID**                                                                                                                        |             |
| **Name**                                                                                                                              |             |
| **What part of the lab did you personally<br/>contribute to (provide a link to the<br/>branch(es)), and what did you learn from it?** |             |

**Member 5:**

| **Details**                                                                                                                           | **Comment** |
|:--------------------------------------------------------------------------------------------------------------------------------------|:------------|
| **Student ID**                                                                                                                        |             |
| **Name**                                                                                                                              |             |
| **What part of the lab did you personally<br/>contribute to (provide a link to the<br/>branch(es)), and what did you learn from it?** |             |

## Video Demonstration

Submit the link to a short video (not more than 5 minutes) demonstrating your solution. Please ensure that the lecturer has rights to view the video.

**Note:** You are required to submit **the link** to the video and **NOT** the
video itself. The video should NOT be uploaded to your repository—that would
be a misuse of GitHub.

The video can be uploaded on YouTube and accessed via a private link. 
Consider these videos as ways of creating your learning portfolio. You can 
use the learning portfolio to showcase your skills and knowledge in the near 
future after you graduate.

**Link to the video:**

https://youtu.be/0dITJIP7AUQ

---

## Data Engineering Exercises

1. **Modify the transformation.** Add a new computed field to the
   transformer, for example `item_category` that classifies items into
   groups (e.g., "Meat-Based Dishes" vs "Vegetable-Based Dishes"). Rebuild the
   transformer container and verify the new field appears in ClickHouse.

2. **Write an analytical query.** Using the ClickHouse CLI, write a
   query that answers: "Which item has the highest total quantity
   ordered?" Use `GROUP BY` and `ORDER BY`.

   ```sql
   SELECT
       item,
       sum(order_quantity) AS total_quantity
   FROM orders FINAL
   GROUP BY item
   ORDER BY total_quantity DESC, item ASC
   LIMIT 1;
   ```

   **Answer:** At the time of checking, Omena has the highest total quantity
   ordered, with 1,407 units. The FINAL modifier reads the current
   version of rows from the ReplacingMergeTree table before aggregation;
   the totals may change as new orders arrive.

3. **Measure pipeline latency.** Run the latency query from Part 3, Step 5.
   What is the average delay between an order being inserted into
   PostgreSQL (`received_at`) and arriving in ClickHouse
   (`processed_at`)? What does this tell you about the pipeline?
   
   **138.97 seconds. This means that records spend longer moving through Kafka.**

4. **Inspect the replication slot.** Debezium creates a PostgreSQL
   replication slot to track its position in the WAL. Inspect it:

    ```bash
       docker exec -it postgres psql -U lab_user -d lab_db \
         -c "SELECT slot_name, plugin, active, restart_lsn FROM pg_replication_slots;"
    ```
   What happens to this slot if the Debezium connector is stopped?
   What risk does an unused replication slot pose to the database?
   (Hint: Start your research by searching for "PostgreSQL replication slot WAL accumulation".)

---
   The active status changes from 'f' to 't'

   Risks posed:

   **-Disk exhaustion and outage:** Postgres SQl cannot write new WAL records once the partioning holding hits 100% capacity

   **-Difficult Recovery:** A disk-full crash leaves the primary unable to restart cleanly because crash recovery itself requires free disk space to write new WAL segments.
   

---

5. **Stop a Kafka broker.** Run `docker stop kafka3` while the pipeline
   is running. Observe that the producer, consumers, and transformer
   all continue operating. Then run `docker start kafka3` and watch the
   broker rejoin the cluster. This is the same fault tolerance exercise
   from Part 2 — verify it still holds in the more complex setup in Part 3 of the lab. Include this in your video demonstration.

## Data Analytics Exercises
1. The `processed_at - received_at` gap represents pipeline latency. Write a 
   ClickHouse query that computes the average latency in seconds for each 
   item. Which item has the highest average latency, and what is a possible
   explanation for this scenario?


---
   *Present your query here:*

---

---
   *Type your response to the question here:*

---

2. Using the benchmark results, extrapolate: if the 500,000-row query takes X
   seconds on PostgreSQL, approximately how long would a 50,000,000-row query
   take? Is PostgreSQL a viable tool for that scale of analytics?

---
   *Type your response to the question here:*

---
