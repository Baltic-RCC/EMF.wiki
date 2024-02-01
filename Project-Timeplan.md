# 2024

Main goals 2024:
1. CGM delivery
2. RMM delivery
3. Refactor and optimization

```mermaid
gantt
    title EMF OS
        by-weekly : milestone, w1, 2024-02-01, 2m
        by-weekly : milestone, w2, 2024-02-15, 2m
        by-weekly : milestone, w3, 2024-02-29, 2m
        by-weekly : milestone, w4, 2024-03-14, 2m
        Quarterly : milestone, q1, 2024-03-28, 2m
        by-weekly : milestone, w5, 2024-04-11, 2m
        by-weekly : milestone, w6, 2024-04-25, 2m
        by-weekly : milestone, w7, 2024-05-09, 2m
        Quarterly : milestone, q2, 2024-05-23, 2m
        by-weekly : milestone, w8, 2024-06-01, 2m

    dateFormat YYYY-MM-DD
    section CGM delivery
        IGM validator          :a1, 2024-02-01, 14d
        ELK/Minio storage      :a1.1, 2024-02-01, 14d
        RabbitMQ inclusion      :a1.2, 2024-02-01, 14d
        QAS report XSLT        :a3, after a1.1, 14d 
        Rabbit for QAS reporting :a4,after a3, 14d
        Initial merging process :a5,after a2, 14d 
        Start of stability phase :a6, after a5, 4w

    section RMM delivery
        Creation of initial tasks for RMM :b1, after q1, 2w
        RMM modifications post merge changes  :b2, after w1, 1w 
        Initial merge process :b3, after b1, 2w
        Start of stability phase :b4, after b3, 4w
```