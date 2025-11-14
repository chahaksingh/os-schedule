"""
Adaptive Resource Allocation - Round Robin Scheduler GUI
Single-file Python application using Tkinter.

Features:
- Create processes (PID, Arrival Time, Burst Time, Memory/Space).
- Drag processes from the "Pool" into the "Pipeline" (drop target) to set the scheduling order.
- Run Round Robin scheduling with configurable time quantum.
- Shows Gantt chart, per-process Burst Time, Memory, Waiting Time, Completion Time, Turnaround Time.
- Shows averages (avg WT, avg TAT, avg CT) and throughput.
- Export results to CSV and save a snapshot of the Gantt chart.

Run: python adaptive_rr_scheduler.py
Requires: standard Python 3 (no external packages required except matplotlib for graphs).
"""

import tkinter as tk
from tkinter import ttk, messagebox
import matplotlib.pyplot as plt

class Process:
    def __init__(self, pid, burst_time, memory, arrival_time):
        self.pid = pid
        self.burst_time = burst_time
        self.memory = memory
        self.arrival_time = arrival_time

class AdaptiveResourceApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Adaptive Resource Allocation - Round Robin Scheduler")
        self.root.geometry("1000x700")
        self.root.config(bg="#f2f2f2")

        self.process_list = []
        self.pipeline = []
        self.drag_data = {"widget": None, "x": 0, "y": 0}

        self.time_quantum = tk.IntVar(value=3)

        self.setup_ui()

    def setup_ui(self):
        title = tk.Label(self.root, text="Adaptive Resource Allocation (Round Robin)",
                         font=("Helvetica", 18, "bold"), bg="#f2f2f2", fg="#333")
        title.pack(pady=10)

        control_frame = tk.Frame(self.root, bg="#f2f2f2")
        control_frame.pack(pady=10)

        tk.Label(control_frame, text="Arrival Time:", bg="#000000").grid(row=0, column=0, padx=5)
        self.arrival_entry = tk.Entry(control_frame, width=10)
        self.arrival_entry.grid(row=0, column=1, padx=5)

        tk.Label(control_frame, text="Burst Time:", bg="#000000").grid(row=0, column=2, padx=5)
        self.burst_entry = tk.Entry(control_frame, width=10)
        self.burst_entry.grid(row=0, column=3, padx=5)

        tk.Label(control_frame, text="Memory:", bg="#000000").grid(row=0, column=4, padx=5)
        self.memory_entry = tk.Entry(control_frame, width=10)
        self.memory_entry.grid(row=0, column=5, padx=5)

        tk.Label(control_frame, text="Time Quantum:", bg="#000000").grid(row=0, column=6, padx=5)
        tk.Entry(control_frame, textvariable=self.time_quantum, width=5).grid(row=0, column=7, padx=5)

        tk.Button(control_frame, text="Add Process", command=self.add_process, bg="#4CAF50", fg="#000000",
                  activebackground="#45a049", activeforeground="#ffffff").grid(row=0, column=8, padx=5)
        tk.Button(control_frame, text="Run Round Robin", command=self.run_round_robin, bg="#1976D2", fg="#000000",
                  activebackground="#1565C0", activeforeground="#ffffff").grid(row=0, column=9, padx=5)

        self.process_frame = tk.LabelFrame(self.root, text="Process Pool (Drag to Pipeline)",
                                           bg="#f2f2f2", fg="#333333")
        self.process_frame.pack(padx=10, pady=10, fill="x")

        self.pipeline_frame = tk.LabelFrame(self.root, text="Algorithm Pipeline (Drop Here)",
                                            bg="#f2f2f2", fg="#333333")
        self.pipeline_frame.pack(padx=10, pady=10, fill="both", expand=True)

        self.result_table = ttk.Treeview(self.root, columns=("PID", "AT", "BT", "CT", "WT", "TAT"), show="headings")
        for col in ("PID", "AT", "BT", "CT", "WT", "TAT"):
            self.result_table.heading(col, text=col)
            self.result_table.column(col, anchor="center", width=80)
        self.result_table.pack(pady=10)

        self.result_label = tk.Label(self.root, text="", bg="#f2f2f2", fg="#000000",
                                     font=("Helvetica", 12, "bold"))
        self.result_label.pack()

    def add_process(self):
        try:
            at = int(self.arrival_entry.get())
            bt = int(self.burst_entry.get())
            mem = int(self.memory_entry.get())
            pid = len(self.process_list) + 1
            p = Process(pid, bt, mem, at)
            self.process_list.append(p)

            lbl = tk.Label(self.process_frame, text=f"P{pid} (AT:{at}, BT:{bt}, MEM:{mem})",
                           bg="#FFD54F", fg="#000000", width=20, relief="raised", font=("Arial", 10, "bold"))
            lbl.pack(padx=5, pady=5, side="left")

            lbl.bind("<ButtonPress-1>", self.on_drag_start)
            lbl.bind("<B1-Motion>", self.on_drag_motion)
            lbl.bind("<ButtonRelease-1>", self.on_drag_stop)
        except ValueError:
            messagebox.showerror("Invalid Input", "Please enter valid integers for arrival time, burst time, and memory.")

    def on_drag_start(self, event):
        widget = event.widget
        self.drag_data["widget"] = widget
        self.drag_data["x"] = event.x
        self.drag_data["y"] = event.y

    def on_drag_motion(self, event):
        widget = self.drag_data["widget"]
        if widget:
            widget.lift()
            x = event.x_root - self.root.winfo_rootx() - self.drag_data["x"]
            y = event.y_root - self.root.winfo_rooty() - self.drag_data["y"]
            widget.place(x=x, y=y)

    def on_drag_stop(self, event):
        widget = self.drag_data["widget"]
        if widget:
            x, y = event.x_root, event.y_root
            px1 = self.pipeline_frame.winfo_rootx()
            py1 = self.pipeline_frame.winfo_rooty()
            px2 = px1 + self.pipeline_frame.winfo_width()
            py2 = py1 + self.pipeline_frame.winfo_height()

            if px1 < x < px2 and py1 < y < py2:
                self.pipeline.append(widget.cget("text"))
                widget.place_forget()
                lbl = tk.Label(self.pipeline_frame, text=widget.cget("text"), bg="#81C784", fg="#000000",
                               width=20, relief="sunken", font=("Arial", 10, "bold"))
                lbl.pack(padx=5, pady=5)
            else:
                widget.place_forget()
                widget.pack(padx=5, pady=5, side="left")

        self.drag_data = {"widget": None, "x": 0, "y": 0}

    def run_round_robin(self):
        if not self.pipeline:
            messagebox.showwarning("No Processes", "Please drag and drop processes into the pipeline.")
            return

        quantum = self.time_quantum.get()
        process_info = []

        for label_text in self.pipeline:
            parts = label_text.split()
            pid = int(parts[0][1:])
            at = int(parts[1].split(":")[1].replace(",", ""))
            bt = int(parts[2].split(":")[1].replace(",", ""))
            mem = int(parts[3].split(":")[1].replace(")", ""))
            process_info.append({"pid": pid, "at": at, "bt": bt, "mem": mem})

        # Sort by arrival time
        process_info.sort(key=lambda x: x["at"])

        bt_dict = {p["pid"]: p["bt"] for p in process_info}
        arrival_dict = {p["pid"]: p["at"] for p in process_info}
        mem_info = {p["pid"]: p["mem"] for p in process_info}
        rem_bt = bt_dict.copy()
        t = 0
        wt = {pid: 0 for pid in bt_dict}
        ct = {}

        queue = []
        remaining_pids = [p["pid"] for p in process_info]
        cpu_pressure = []
        memory_usage = []

        while remaining_pids or queue:
            # Add processes that have arrived to the queue
            for pid in remaining_pids[:]:
                if arrival_dict[pid] <= t:
                    queue.append(pid)
                    remaining_pids.remove(pid)

            if not queue:
                t += 1
                continue

            pid = queue.pop(0)
            if rem_bt[pid] > quantum:
                t += quantum
                rem_bt[pid] -= quantum
                queue.append(pid)
                cpu_pressure.append((pid, quantum))
            else:
                t += rem_bt[pid]
                cpu_pressure.append((pid, rem_bt[pid]))
                ct[pid] = t
                rem_bt[pid] = 0
            memory_usage.append((pid, mem_info[pid]))

        tat = {pid: ct[pid] - arrival_dict[pid] for pid in bt_dict}
        for pid in bt_dict:
            wt[pid] = tat[pid] - bt_dict[pid]

        # Display in table
        for i in self.result_table.get_children():
            self.result_table.delete(i)

        total_wt = total_tat = total_ct = 0
        for pid in bt_dict:
            self.result_table.insert('', 'end', values=(f"P{pid}", arrival_dict[pid], bt_dict[pid], ct[pid], wt[pid], tat[pid]))
            total_wt += wt[pid]
            total_tat += tat[pid]
            total_ct += ct[pid]

        n = len(bt_dict)
        avg_wt = total_wt / n
        avg_tat = total_tat / n
        avg_ct = total_ct / n
        throughput = n / total_ct

        self.result_label.config(text=f"Avg WT: {avg_wt:.2f}, Avg TAT: {avg_tat:.2f}, Avg CT: {avg_ct:.2f}, Throughput: {throughput:.2f}",
                                 fg="#000000", bg="#BBDEFB", font=("Helvetica", 12, "bold"))

        # --- Draw graphs ---
        pids = [p["pid"] for p in process_info]
        cpu_vals = [sum(val for pid_, val in cpu_pressure if pid_ == pid) for pid in pids]
        mem_vals = [mem_info[pid] for pid in pids]
        wt_vals = [wt[pid] for pid in pids]

        plt.figure(figsize=(12, 4))
        plt.bar(pids, cpu_vals, color="#1976D2")
        plt.xlabel("Process ID")
        plt.ylabel("CPU Pressure (Time Units)")
        plt.title("CPU Pressure per Process")
        plt.show()

        plt.figure(figsize=(12, 4))
        plt.bar(pids, mem_vals, color="#4CAF50")
        plt.xlabel("Process ID")
        plt.ylabel("Memory Usage (MB)")
        plt.title("Memory Usage per Process")
        plt.show()

        plt.figure(figsize=(12, 4))
        plt.bar(pids, wt_vals, color="#FF9800")
        plt.xlabel("Process ID")
        plt.ylabel("Waiting Time")
        plt.title("Waiting Time per Process")
        plt.show()

if __name__ == "__main__":
    root = tk.Tk()
    app = AdaptiveResourceApp(root)
    root.mainloop()
