```
struct task
{
  task *next;                    // Next task on the list (reserved)
  task *last;                    // Previous task on the list (reserved)
  task *ptp;                     // Parent task (reserved)
  task *ctp;                     // Child task (reserved)
  void (__cdecl *exec)(task *);  // Main ("Executor") function (runs every frame when the game is not paused)
  void (__cdecl *disp)(task *);  // Display function (runs every frame when the game is paused)
  void (__cdecl *dest)(task *);  // Destructor function (runs once when the task is destroyed)
  OBJ_CONDITION *ocp;            // Used by SET objects
  taskwk *twp;                   // Task Worker (see below)
  motionwk *mwp;                 // Motion Worker (see below)
  forcewk *fwp;                  // Force Worker (see below)
  anywk *awp;                    // Any Worker (see below)
  void *thp;                     // Thread (reserved)
};
```