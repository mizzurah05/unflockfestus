<style>
  /* Hide the default GitHub Pages theme "View on GitHub" button */
  .page-header a.btn,
  a.btn[href*="github.com"] {
    display: none !important;
  }

  .mwc-app-wrap {
    max-width: 720px;
    margin: 2rem auto;
    padding: 0 1rem;
    font-family: system-ui, -apple-system, sans-serif;
    color: #111827;
  }
  .mwc-app-card {
    background: #f9fafb;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    padding: 1.75rem;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  }
  .mwc-field { margin-bottom: 1rem; }
  .mwc-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  @media (max-width: 640px) { .mwc-row { grid-template-columns: 1fr; } }
  .mwc-label {
    display: block;
    font-weight: 700;
    margin-bottom: 0.35rem;
    font-size: 0.95rem;
  }
  .mwc-input {
    width: 100%;
    box-sizing: border-box;
    padding: 0.6rem 0.75rem;
    border: 1px solid #d1d5db;
    border-radius: 6px;
    background: #fff;
    font-size: 1rem;
  }
  .mwc-input:focus {
    outline: none;
    border-color: #000;
    box-shadow: 0 0 0 2px rgba(0,0,0,0.15);
  }
  .mwc-dropzone {
    border: 2px dashed #9ca3af;
    border-radius: 8px;
    background: #fff;
    padding: 1.5rem;
    text-align: center;
    cursor: pointer;
    transition: border-color 0.15s, background-color 0.15s;
  }
  .mwc-dropzone:hover, .mwc-dropzone.dragover {
    border-color: #000;
    background: #f3f4f6;
  }
  .mwc-file-list {
    list-style: none;
    padding: 0;
    margin: 0.75rem 0 0;
  }
  .mwc-file-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #fff;
    border: 1px solid #d1d5db;
    border-radius: 6px;
    padding: 0.5rem 0.75rem;
    margin-bottom: 0.5rem;
    font-size: 0.9rem;
  }
  .mwc-remove-btn {
    background: none;
    border: none;
    color: #dc2626;
    font-weight: 700;
    cursor: pointer;
  }
  .mwc-submit-btn {
    width: 100%;
    background: #000;
    color: #fff;
    border: none;
    border-radius: 6px;
    padding: 0.85rem 1.25rem;
    font-size: 1.1rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    cursor: pointer;
    margin-top: 0.5rem;
  }
  .mwc-submit-btn:hover { background: #ee202e; }
  .mwc-submit-btn:disabled { opacity: 0.6; cursor: not-allowed; }
  .mwc-status {
    margin-top: 1.25rem;
    padding: 1rem;
    border-radius: 8px;
    text-align: center;
    font-weight: 700;
    font-size: 1.05rem;
  }
  .mwc-status.success {
    background: #dcfce7;
    color: #14532d;
    border: 2px solid #4ade80;
  }
  .mwc-status.error {
    background: #fee2e2;
    color: #7f1d1d;
    border: 2px solid #f87171;
  }
  .hidden { display: none; }
</style>

<div class="mwc-app-wrap">
  <h2>Submit Your Application</h2>
  <p>Please complete the form below and attach your application materials (resume, cover letter, work samples, etc.).</p>

  <form id="jobAppForm" class="mwc-app-card">
    <div class="mwc-field">
      <label for="fullName" class="mwc-label">Full Name *</label>
      <input type="text" id="fullName" name="fullName" required class="mwc-input" />
    </div>

    <div class="mwc-row">
      <div class="mwc-field">
        <label for="email" class="mwc-label">Email Address *</label>
        <input type="email" id="email" name="email" required class="mwc-input" />
      </div>
      <div class="mwc-field">
        <label for="phone" class="mwc-label">Phone Number *</label>
        <input type="tel" id="phone" name="phone" required class="mwc-input" />
      </div>
    </div>

    <div class="mwc-row">
      <div class="mwc-field">
        <label for="city" class="mwc-label">City *</label>
        <input type="text" id="city" name="city" required class="mwc-input" />
      </div>
      <div class="mwc-field">
        <label for="state" class="mwc-label">State *</label>
        <input type="text" id="state" name="state" required placeholder="e.g. MO" class="mwc-input" />
      </div>
    </div>

    <div class="mwc-field">
      <label for="position" class="mwc-label">Position Applied For *</label>
      <select id="position" name="position" required class="mwc-input">
        <option value="" disabled selected>Select a position</option>
        <option value="Community Organizer - St. Louis">Community Organizer - St. Louis</option>
        <option value="Community Organizer - Kansas City">Community Organizer - Kansas City</option>
      </select>
    </div>

    <div class="mwc-field">
      <label for="attachments" class="mwc-label">Upload Application Files *</label>
      <p style="font-size:0.85rem;color:#4b5563;margin:0 0 0.5rem;">
        Attach your resume, cover letter, or work samples. You can select or drag in multiple files at once.
      </p>
      <div id="dropZone" class="mwc-dropzone">
        <input type="file" id="attachments" multiple accept=".pdf,.doc,.docx,.png,.jpg,.jpeg,.txt" class="hidden" />
        <p style="font-weight:700;margin:0 0 0.25rem;">Click to Browse Files or Drag &amp; Drop Here</p>
        <p style="font-size:0.8rem;color:#6b7280;margin:0;">
          Supports PDF, Word (.doc, .docx), images (.jpg, .png), and text files up to 15MB total.
        </p>
      </div>
      <div id="fileListContainer" class="hidden">
        <ul id="fileList" class="mwc-file-list"></ul>
      </div>
    </div>

    <button type="submit" id="submitBtn" class="mwc-submit-btn">Submit Application</button>
  </form>

  <div id="jobStatus" class="mwc-status hidden" role="status" aria-live="polite"></div>
</div>

<script>
(function () {
  const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyMJScdedHPwc-vsZUFBwPSlRHnEc3AAI6dplcQWtyJcVbHrumqYt4Zy3OYbAw03IYeIQ/exec";
  const form = document.getElementById("jobAppForm");
  const dropZone = document.getElementById("dropZone");
  const fileInput = document.getElementById("attachments");
  const fileListContainer = document.getElementById("fileListContainer");
  const fileList = document.getElementById("fileList");
  const submitBtn = document.getElementById("submitBtn");
  const statusBox = document.getElementById("jobStatus");
  let selectedFiles = [];

  function showJobStatus(message, type) {
    statusBox.textContent = message;
    statusBox.className = "mwc-status " + type;
  }

  dropZone.addEventListener("click", () => fileInput.click());
  dropZone.addEventListener("dragover", (e) => {
    e.preventDefault();
    dropZone.classList.add("dragover");
  });
  dropZone.addEventListener("dragleave", () => dropZone.classList.remove("dragover"));
  dropZone.addEventListener("drop", (e) => {
    e.preventDefault();
    dropZone.classList.remove("dragover");
    if (e.dataTransfer?.files?.length) addFiles(e.dataTransfer.files);
  });
  fileInput.addEventListener("change", () => {
    if (fileInput.files?.length) addFiles(fileInput.files);
    fileInput.value = "";
  });

  function addFiles(newFiles) {
    Array.from(newFiles).forEach((file) => {
      if (!selectedFiles.some((f) => f.name === file.name && f.size === file.size)) {
        selectedFiles.push(file);
      }
    });
    renderFileList();
  }

  function renderFileList() {
    fileList.innerHTML = "";
    if (selectedFiles.length === 0) {
      fileListContainer.classList.add("hidden");
      return;
    }
    fileListContainer.classList.remove("hidden");
    selectedFiles.forEach((file, index) => {
      const li = document.createElement("li");
      li.className = "mwc-file-item";

      const span = document.createElement("span");
      span.textContent = `${file.name} (${(file.size / 1024 / 1024).toFixed(2)} MB)`;

      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "mwc-remove-btn";
      btn.textContent = "Remove";
      btn.addEventListener("click", () => {
        selectedFiles.splice(index, 1);
        renderFileList();
      });

      li.appendChild(span);
      li.appendChild(btn);
      fileList.appendChild(li);
    });
  }

  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    if (selectedFiles.length === 0) {
      showJobStatus("Please attach at least one file to upload.", "error");
      return;
    }
    const totalSize = selectedFiles.reduce((sum, f) => sum + f.size, 0);
    if (totalSize > 15 * 1024 * 1024) {
      showJobStatus("Total file size exceeds 15MB. Please compress files or remove large images.", "error");
      return;
    }

    submitBtn.disabled = true;
    submitBtn.textContent = "Uploading & Submitting...";
    statusBox.classList.add("hidden");

    try {
      const uploadedFiles = await Promise.all(
        selectedFiles.map(
          (file) =>
            new Promise((resolve, reject) => {
              const reader = new FileReader();
              reader.onload = () =>
                resolve({
                  fileName: file.name,
                  fileType: file.type,
                  fileData: String(reader.result).split(",")[1],
                });
              reader.onerror = () => reject(reader.error);
              reader.readAsDataURL(file);
            })
        )
      );

      const payload = {
        fullName: form.fullName.value.trim(),
        email: form.email.value.trim(),
        phone: form.phone.value.trim(),
        city: form.city.value.trim(),
        state: form.state.value.trim(),
        position: form.position.value.trim(),
        files: uploadedFiles,
      };

      const response = await fetch(SCRIPT_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(payload),
      });

      const responseText = await response.text();
      let data;
      try {
        data = JSON.parse(responseText);
      } catch {
        throw new Error("Unexpected response from application server.");
      }

      if (!response.ok || data.result !== "success") {
        throw new Error(data.error || "Submission failed");
      }

      form.reset();
      selectedFiles = [];
      renderFileList();
      showJobStatus("Application submitted successfully! Thank you.", "success");
    } catch (err) {
      console.error(err);
      showJobStatus(
        err instanceof Error && err.message
          ? err.message
          : "Error submitting application. Please try again.",
        "error"
      );
    } finally {
      submitBtn.disabled = false;
      submitBtn.textContent = "Submit Application";
    }
  });
})();
</script>
