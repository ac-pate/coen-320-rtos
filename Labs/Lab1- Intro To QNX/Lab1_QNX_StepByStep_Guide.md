# COEN 320 — Lab 1 Step-by-Step Guide (QNX)

This guide is a cleaned, ready-to-follow version of your lab handout.

---

## 1) One-time setup

- Make sure QNX SDP + Momentics is installed.
- Ensure Raspberry Pi4 target is powered and connected.
- Ensure `qconn` is running on the target.
- Launch Momentics from the `qnx` desktop icon.
- Choose a workspace location (recommended: `G:\realtime`).

---

## 2) Part 1 — Hello World (C)

### Steps
1. Open Momentics: `File > New > QNX Project`.
2. Choose **QNX Executable**.
3. Project name: `Lab1_HelloWorld`.
4. Language: `C`.
5. CPU Variant: `aarch64le`.
6. Open `Lab1_HelloWorld.c` and paste the code below.
7. Save (`Ctrl+S`).
8. Build: right-click project -> **Build Project**.
9. Configure target: create a **QNX Target** with IP (e.g., `192.168.141.9/.10/.11/.12`).
10. Run: right-click project -> `Run As > QNX C/C++ Application`.
11. Verify output in Target Console.

### Code (Part 1)
```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("Hello from QNX Neutrino RTOS!\n");
    sleep(1);
    return 0;
}
```

---

## 3) Part 2 — Monitoring process performance

### Steps
1. In the same project, replace `main()` with loop version below.
2. Build and run.
3. Open **QNX System Information** perspective.
4. Inspect:
   - Process Information (PID, TID, start time)
   - Memory Information
   - Signal Information
   - Connection Information

### Code (Part 2)
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(void) {
    int i = 0;
    while (i < 30) {
        printf("%d, Hello World!!!\n", i);
        sleep(2);
        i++;
    }
    return EXIT_SUCCESS;
}
```

---

## 4) Part 3 — Creating and controlling threads (C + pthread)

### Steps
1. Create a new project: `Lab1_<YourName>_MThreads`.
2. Language `C`, CPU `aarch64le`.
3. Replace source with code below.
4. Build and run.
5. Observe interleaved output from Thread A and Thread B.
6. Open Process Information view and verify separate thread entries.

### Code (Part 3)
```c
#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

void* thread_a_func(void* arg) {
    int i = 0;
    while (i < 10) {
        printf("Thread A: %d\n", i);
        sleep(2);
        i++;
    }
    printf("Thread A: Exiting.\n");
    return NULL;
}

void* thread_b_func(void* arg) {
    int i = 0;
    while (i < 15) {
        printf("  Thread B: %d\n", i);
        sleep(1);
        i++;
    }
    printf("  Thread B: Exiting.\n");
    return NULL;
}

int main(void) {
    pthread_t tid_a, tid_b;

    printf("Main thread: Starting multi-threading demo.\n");

    if (pthread_create(&tid_a, NULL, thread_a_func, NULL) != 0) {
        perror("pthread_create for Thread A failed");
        return 1;
    }

    if (pthread_create(&tid_b, NULL, thread_b_func, NULL) != 0) {
        perror("pthread_create for Thread B failed");
        return 1;
    }

    pthread_join(tid_a, NULL);
    pthread_join(tid_b, NULL);

    printf("Main thread: All threads finished. Exiting application.\n");
    return 0;
}
```

---

## 5) Part 4 — Thread priorities and preemption

### Steps
1. Create project: `Lab1_<YourName>_PControl`.
2. Language `C`, CPU `aarch64le`.
3. Paste code below.
4. Build and run baseline scenario (HP > MP > LP).
5. Scenario 1: reverse priorities.
6. Scenario 2: set all same priority under `SCHED_FIFO`.
7. Record output and compare scheduling behavior.

### Code (Part 4)
```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>
#include <unistd.h>

volatile int shared_counter = 0;

void* hp_thread_func(void* arg) {
    printf("HP Thread: Started. My priority is %d\n", sched_get_priority_max(SCHED_FIFO));
    for (int i = 0; i < 5; i++) {
        shared_counter++;
        printf("HP Thread: Counter = %d\n", shared_counter);
        usleep(1000);
    }
    printf("HP Thread: Finished.\n");
    return NULL;
}

void* mp_thread_func(void* arg) {
    printf("  MP Thread: Started. My priority is %d\n", sched_get_priority_max(SCHED_FIFO) - 1);
    for (int i = 0; i < 5; i++) {
        shared_counter++;
        printf("  MP Thread: Counter = %d\n", shared_counter);
        usleep(1000);
    }
    printf("  MP Thread: Finished.\n");
    return NULL;
}

void* lp_thread_func(void* arg) {
    printf("    LP Thread: Started. My priority is %d\n", sched_get_priority_max(SCHED_FIFO) - 2);
    for (int i = 0; i < 5; i++) {
        shared_counter++;
        printf("    LP Thread: Counter = %d\n", shared_counter);
        usleep(1000);
    }
    printf("    LP Thread: Finished.\n");
    return NULL;
}

int main(void) {
    pthread_t tid_hp, tid_mp, tid_lp;
    pthread_attr_t attr;
    struct sched_param param;
    int policy = SCHED_FIFO;

    printf("Main thread: Starting thread priorities and preemption demo.\n");

    pthread_attr_init(&attr);
    pthread_attr_setschedpolicy(&attr, policy);
    pthread_attr_setinheritsched(&attr, PTHREAD_EXPLICIT_SCHED);

    int max_prio = sched_get_priority_max(SCHED_FIFO);
    if (max_prio == -1) {
        perror("sched_get_priority_max failed");
        return 1;
    }
    printf("Main thread: Max SCHED_FIFO priority: %d\n", max_prio);

    param.sched_priority = max_prio;
    pthread_attr_setschedparam(&attr, &param);
    if (pthread_create(&tid_hp, &attr, hp_thread_func, NULL) != 0) {
        perror("pthread_create for HP Thread failed");
        return 1;
    }

    param.sched_priority = max_prio - 1;
    pthread_attr_setschedparam(&attr, &param);
    if (pthread_create(&tid_mp, &attr, mp_thread_func, NULL) != 0) {
        perror("pthread_create for MP Thread failed");
        return 1;
    }

    param.sched_priority = max_prio - 2;
    pthread_attr_setschedparam(&attr, &param);
    if (pthread_create(&tid_lp, &attr, lp_thread_func, NULL) != 0) {
        perror("pthread_create for LP Thread failed");
        return 1;
    }

    pthread_attr_destroy(&attr);

    pthread_join(tid_hp, NULL);
    pthread_join(tid_mp, NULL);
    pthread_join(tid_lp, NULL);

    printf("Main thread: All priority threads finished. Final counter: %d\n", shared_counter);
    return 0;
}
```

---

## 6) Part 5 — Race condition (C++ project)

Create a **QNX C++ project** for this part.

### 6.1 Race-condition demo code
```cpp
#include <iostream>
#include <pthread.h>

int shared_counter = 0;
const int iterations = 100000000;

void* increment(void* arg) {
    for (int i = 0; i < iterations; i++) {
        shared_counter++;
    }
    return nullptr;
}

int main() {
    pthread_t thread1, thread2;

    std::cout << "Starting two threads..." << std::endl;
    std::cout << "Expected final value: " << 2 * iterations << std::endl;

    pthread_create(&thread1, nullptr, increment, nullptr);
    pthread_create(&thread2, nullptr, increment, nullptr);

    pthread_join(thread1, nullptr);
    pthread_join(thread2, nullptr);

    std::cout << "Actual final value: " << shared_counter << std::endl;
    if (shared_counter != 2 * iterations) {
        std::cout << "RACE CONDITION DETECTED! Lost "
                  << (2 * iterations - shared_counter)
                  << " increments" << std::endl;
    } else {
        std::cout << "No race condition occurred" << std::endl;
    }

    return 0;
}
```

### 6.2 Fixed version (no mutex/atomics/semaphores)
```cpp
#include <iostream>
#include <pthread.h>

const int iterations = 100000000;

void* increment_local(void* arg) {
    long long* local_count = new long long(0);
    for (int i = 0; i < iterations; i++) {
        (*local_count)++;
    }
    return local_count;
}

int main() {
    pthread_t thread1, thread2;
    void* ret1 = nullptr;
    void* ret2 = nullptr;

    std::cout << "Starting two threads..." << std::endl;
    std::cout << "Expected final value: " << 2LL * iterations << std::endl;

    pthread_create(&thread1, nullptr, increment_local, nullptr);
    pthread_create(&thread2, nullptr, increment_local, nullptr);

    pthread_join(thread1, &ret1);
    pthread_join(thread2, &ret2);

    long long count1 = *static_cast<long long*>(ret1);
    long long count2 = *static_cast<long long*>(ret2);
    delete static_cast<long long*>(ret1);
    delete static_cast<long long*>(ret2);

    long long final_value = count1 + count2;
    std::cout << "Actual final value: " << final_value << std::endl;

    if (final_value == 2LL * iterations) {
        std::cout << "Race condition avoided by removing concurrent shared writes." << std::endl;
    }

    return 0;
}
```

---

## 7) Screenshot checklist (for report)

Take these screenshots and label them clearly:

1. Project creation settings for `Lab1_HelloWorld` (language + CPU variant).
2. Successful build output (`Build Finished`).
3. Target connection setup/status (IP + connected).
4. Target console showing `Hello from QNX Neutrino RTOS!`.
5. Process Information view showing `Lab1_HelloWorld` with PID/TID.
6. Process + one system view (Memory or Signal) while Part 2 runs.
7. Part 3 console output showing interleaving of Thread A / Thread B.
8. Part 3 Process Information showing multiple threads in same process.
9. Part 4 Scenario 1 console (different priorities).
10. Part 4 reverse-priority console.
11. Part 4 same-priority (`SCHED_FIFO`) console.
12. Part 5 race demo output (incorrect final value).
13. Part 5 fixed output (correct final value).

---

## 8) Report structure (quick map)

### I. Introduction (10%)
- Define RTOS + key characteristics.
- State lab objectives.

### II. QNX setup (20%)
- Brief setup/build/run procedure.
- Include screenshots from Part 1/2.
- Mention PID/TID observed.

### III. Creating and controlling threads (30%)
- Include full Part 3 code.
- Include execution output.
- Analyze behavior, process vs thread, `pthread_join()` role.

### IV. Priorities, preemption, race condition (30%)
- Include full Part 4 code.
- Include Scenario outputs and explanation.
- Include race demo + fixed approach + explanation.

### V. Conclusion (10%)
- Summarize what you learned about QNX, threading, preemption, and race conditions.
