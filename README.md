# Lab Report

**Name:** Kashish Raj M  
**SRN:** PES1UG24CS220   
**Repository:**  os-u4-orange-problem  
**Platform:** Ubuntu 22.04    

---

## Phase 1 — Object Storage

**Screenshot 1a**  
_Object creation and storage output_
<img width="732" height="186" alt="1A" src="https://github.com/user-attachments/assets/c0d33ac8-2da4-4a2b-8f5c-6ec3b30a8979" />


**Screenshot 1b**  
_Object verification and test results_
<img width="792" height="93" alt="1B" src="https://github.com/user-attachments/assets/92059e07-dba7-4c87-97d5-050f47069466" /><


---

## Phase 2 — Tree Objects

**Screenshot 2a**  
_Tree serialization and parsing output_
<img width="541" height="114" alt="2A" src="https://github.com/user-attachments/assets/55ab2933-e0c7-4658-a131-55362a6b6a62" />
**Screenshot 2b**  
_Deterministic tree structure verification_
<img width="869" height="74" alt="2B" src="https://github.com/user-attachments/assets/163eeb66-78f9-4310-ba5c-b32fd9b38983" />
<img width="871" height="92" alt="2B(2)" src="https://github.com/user-attachments/assets/6bb0e6a2-e56b-47e9-a061-b262f9f234fb" />

---

## Phase 3 — Index / Staging Area

**Screenshot 3a**  
_Using `pes add` and staging files_
<img width="588" height="466" alt="Screenshot 2026-04-21 at 9 36 35 PM" src="https://github.com/user-attachments/assets/db36c1e0-a5ff-497f-b118-e9a82355a7d6" />



**Screenshot 3b**  
_Verification of index functionality_
<img width="868" height="84" alt="3B" src="https://github.com/user-attachments/assets/fdb60809-e370-4109-a65d-4f2a461038e3" />


---

## Phase 4 — Commits and History

**Screenshot 4a**  
`./pes log` showing multiple commits and history traversal  
<img width="726" height="347" alt="4A" src="https://github.com/user-attachments/assets/d8dfee6e-ade5-434a-b7d7-15b600cdb5c2" />

**Screenshot 4b**  
`find .pes -type f | sort` showing object store growth after commits  
<img width="725" height="266" alt="4B" src="https://github.com/user-attachments/assets/d5f721c9-3df9-4b79-82d4-1d65864699fb" />


**Screenshot 4c**  
`cat .pes/refs/heads/main` and `cat .pes/HEAD` showing reference chain  
<img width="660" height="76" alt="4C" src="https://github.com/user-attachments/assets/8a85c37c-89e4-4f0c-aad1-bac62f9af3ff" />


---

## Final Test

### Final Test — Part 1  
_Initialization and file staging_ and _Commit creation and object storage_
<img width="751" height="783" alt="Screenshot 2026-04-21 at 7 44 07 PM" src="https://github.com/user-attachments/assets/18e14636-83a8-40b8-8559-ed4ca69beef0" />


### Final Test — Part 2  
_Log traversal and verification_
<img width="728" height="838" alt="Screenshot 2026-04-21 at 7 44 18 PM" src="https://github.com/user-attachments/assets/584120b3-1182-4a09-9e66-13017332aa75" />

---

## Analysis Questions

### Q5.1 — Implementing pes checkout <branch>

To implement pes checkout <branch>, the repository must update .pes/HEAD and the branch reference under .pes/refs/heads/<branch>. If the checkout is to a normal branch, HEAD should continue pointing to the branch name rather than a raw commit hash. The working directory must then be rewritten so it matches the tree of the target commit: files that no longer exist on the target branch must be removed, files that differ must be replaced, and new files and directories from the target branch must be created.

This operation is complex because it must protect user data. Checkout cannot blindly overwrite tracked files if the user has uncommitted local changes. It also has to handle nested directories, deletions, file modes, and untracked files that might be clobbered by the switch.

---

### Q5.2 — Detecting dirty working directory conflicts

A dirty working directory conflict can be detected by comparing the current working directory, the index, and the target branch’s tree. For each tracked path, compare the file in the working directory against the index metadata first. If size or modification time changed, the file may be dirty. For a stronger check, hash the working file and compare it against the blob hash stored in the index. Then compare the target branch’s tree entry for that path with the current staged version.

If a tracked file is modified locally and the target branch has a different version of that same file, checkout should refuse. In other words, checkout must stop whenever switching branches would overwrite uncommitted changes.

---

### Q5.3 — Detached HEAD

Detached HEAD means HEAD stores a commit hash directly instead of a branch reference. Commits made in this state still create valid new commit objects, but no branch pointer is advanced to remember them. The new commits are reachable only through the direct HEAD history until the user switches away.

A user can recover detached-HEAD commits by creating a new branch at the commit hash, or by updating an existing branch reference to that hash. If the hash is still known, the commit history can be preserved without loss.

---

### Q6.1 — Garbage collection and space reclamation

Garbage collection should begin from all branch tips and from HEAD if it points directly to a commit. From those roots, the algorithm recursively traverses commit parents and commit trees, and then each tree’s child blobs and subtrees. Every visited object hash is inserted into a hash set to avoid revisiting the same object multiple times.

After traversal, any object not in the reachable set can be deleted. A hash set is the right data structure because lookups are fast and duplicates are naturally eliminated. With 100,000 commits and 50 branches, the number of objects visited is approximately the number of unique reachable commits plus the trees and blobs they reference. Because branches usually share history, the traversal is closer to the size of the reachable graph than to 50 times the number of commits.

---

### Q6.2 — Why concurrent GC is dangerous

Running garbage collection concurrently with commit creation is dangerous because commit creation is multi-step. A commit may write blobs first, then trees, then the commit object, and finally update the branch ref. If GC runs in the middle, it may see the new blob or tree as unreachable and delete it before the commit object or ref update makes it reachable.

Git avoids this with locking, atomic ref updates, and grace periods before pruning unreachable objects. Recently created or recently referenced objects are not deleted immediately, which prevents GC from racing against in-progress commits.

---
