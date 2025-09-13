<template>
  <div class="app-wrapper">
    <div class="launcher-container">
      <div class="header">
        <h1> External App Launcher</h1>
        <p class="subtitle">Launch your favorite external apps directly from Nextcloud</p>
        <button @click="openModal()" class="add-btn">
          <span>+</span> Add New App
        </button>
      </div>

      <div v-if="apps.length === 0" class="empty-state">
        <div class="empty-icon">📱</div>
        <h3>No apps added yet</h3>
        <p>Click "Add New App" to get started with your personal app collection</p>
      </div>

      <div v-else class="apps-section">
        <div class="section-header">
          <h2>Your Apps ({{ apps.length }})</h2>
          <div class="view-toggle">
            <button @click="viewMode = 'grid'" :class="{ active: viewMode === 'grid' }">Grid</button>
            <button @click="viewMode = 'list'" :class="{ active: viewMode === 'list' }">List</button>
          </div>
        </div>

        <div :class="['apps-container', viewMode]">
          <div v-for="(app, i) in apps" :key="i" class="app-card">
            <div class="app-icon-container">
              <img :src="app.icon || defaultIcon" alt="App Icon" class="app-icon" />
              <div class="app-status">✓</div>
            </div>
            <div class="app-content">
              <h3 class="app-name">{{ app.name }}</h3>
              <p class="app-url">{{ formatUrl(app.url) }}</p>
              <div class="app-actions">
                <button @click="launchApp(app)" class="btn-launch" title="Launch App">
                  <span>🔗</span> Launch
                </button>
                <button @click="editApp(i)" class="btn-edit" title="Edit App">
                  <span>✏️</span>
                </button>
                <button @click="deleteApp(i)" class="btn-delete" title="Delete App">
                  <span>🗑️</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Add/Edit Modal -->
    <div v-if="showModal" class="modal-overlay" @click="closeModal">
      <div class="modal-dialog" @click.stop>
        <div class="modal-header">
          <h2>{{ editIndex === -1 ? '➕ Add New App' : '✏️ Edit App' }}</h2>
          <button @click="closeModal" class="close-btn">&times;</button>
        </div>
        
        <form @submit.prevent="saveApp" class="modal-form">
          <div class="form-group">
            <label>App Name *</label>
            <input 
              v-model="formApp.name" 
              type="text" 
              placeholder="e.g. Google Drive, Slack, Notion..." 
              required 
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label>App URL *</label>
            <input 
              v-model="formApp.url" 
              type="url" 
              placeholder="https://example.com" 
              required 
              class="form-input"
            />
          </div>

          <div class="form-group">
            <label>Custom Icon (optional)</label>
            <div class="file-input-wrapper">
              <input 
                type="file" 
                accept="image/*" 
                @change="onIconSelected" 
                class="file-input"
                id="iconInput"
              />
              <label for="iconInput" class="file-label">
                📁 Choose Icon
              </label>
            </div>
            <div v-if="formApp.icon" class="icon-preview">
              <img :src="formApp.icon" alt="Preview" />
              <span>Icon preview</span>
            </div>
          </div>

          <div class="modal-actions">
            <button type="button" @click="closeModal" class="btn-cancel">
              Cancel
            </button>
            <button type="submit" class="btn-save">
              {{ editIndex === -1 ? 'Add App' : 'Save Changes' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Preview Modal -->
    <div v-if="previewUrl" class="modal-overlay" @click="closePreview">
      <div class="preview-dialog" @click.stop>
        <div class="preview-header">
          <h3>{{ previewTitle }}</h3>
          <div class="preview-controls">
            <button @click="openInNewTab" class="btn-external">Open in New Tab</button>
            <button @click="closePreview" class="close-btn">&times;</button>
          </div>
        </div>
        <div class="preview-content">
          <iframe
            :src="previewUrl"
            frameborder="0"
            sandbox="allow-scripts allow-forms allow-same-origin allow-popups"
            class="preview-frame"
          ></iframe>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'

const defaultIcon = 'https://cdn-icons-png.flaticon.com/512/3135/3135715.png'

const apps = ref([])
const showModal = ref(false)
const formApp = ref({ name: '', url: '', icon: '' })
const editIndex = ref(-1)
const previewUrl = ref('')
const previewTitle = ref('')
const viewMode = ref('grid')

onMounted(() => {
  const data = localStorage.getItem('nextcloud-apps')
  if (data) {
    try {
      apps.value = JSON.parse(data)
    } catch {}
  }
})

watch(apps, (newVal) => {
  localStorage.setItem('nextcloud-apps', JSON.stringify(newVal))
}, { deep: true })

function openModal() {
  showModal.value = true
  formApp.value = { name: '', url: '', icon: '' }
  editIndex.value = -1
}

function editApp(i) {
  showModal.value = true
  editIndex.value = i
  formApp.value = { ...apps.value[i] }
}

function saveApp() {
  if (!formApp.value.name || !formApp.value.url) return
  
  if (editIndex.value === -1) {
    apps.value.push({ ...formApp.value })
  } else {
    apps.value[editIndex.value] = { ...formApp.value }
  }
  closeModal()
}

function closeModal() {
  showModal.value = false
}

function deleteApp(i) {
  if (confirm(`Delete "${apps.value[i].name}"?`)) {
    apps.value.splice(i, 1)
  }
}

function launchApp(app) {
  if (confirm(`Preview "${app.name}" here?\nCancel = open in new tab`)) {
    previewUrl.value = app.url
    previewTitle.value = app.name
  } else {
    window.open(app.url, '_blank', 'noopener')
  }
}

function closePreview() {
  previewUrl.value = ''
  previewTitle.value = ''
}

function openInNewTab() {
  window.open(previewUrl.value, '_blank', 'noopener')
  closePreview()
}

function onIconSelected(event) {
  const file = event.target.files[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = (e) => {
    formApp.value.icon = e.target.result
  }
  reader.readAsDataURL(file)
}

function formatUrl(url) {
  try {
    const urlObj = new URL(url)
    return urlObj.hostname
  } catch {
    return url.length > 40 ? url.substring(0, 40) + '...' : url
  }
}
</script>

<style>
.app-wrapper {
  min-height: 100vh;
  background: linear-gradient(135deg, #0099e5 0%, #00a7f7 100%);
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  padding: 20px;
}
.launcher-container {
  max-width: 1200px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.98);
  border-radius: 18px;
  box-shadow: 0 8px 32px rgb(0 163 221 / 16%);
  border: 2px solid #0082c9;
  overflow: hidden;
}
.header {
  background: linear-gradient(135deg, #0082c9 0%, #0099e5 100%);
  color: white;
  padding: 40px 30px 28px 30px;
  text-align: center;
  position: relative;
}
.header h1 {
  font-size: 2.2rem;
  margin-bottom: 10px;
  font-weight: 600;
  letter-spacing: 1px;
}
.subtitle {
  font-size: 1.1rem;
  opacity: 0.95;
  margin-bottom: 24px;
}
.add-btn {
  background: rgba(255,255,255,0.2);
  color: white;
  border: 2px solid rgba(255,255,255,0.45);
  padding: 12px 30px;
  border-radius: 50px;
  font-size: 1rem;
  cursor: pointer;
  transition: 0.25s;
  box-shadow: 0 2px 8px 0 #009be533;
  position: relative;
}
.add-btn:hover {
  background: #00a7f7;
  color: white;
}

.empty-state {
  text-align: center;
  padding: 60px 30px;
  color: #627e91;
}
.empty-icon {
  font-size: 3rem;
  margin-bottom: 18px;
  opacity: 0.8;
}
.empty-state h3 {
  font-size: 1.3rem;
  margin-bottom: 10px;
  color: #009be5;
}

.apps-section {
  padding: 30px;
}
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 28px;
}
.section-header h2 {
  color: #009be5;
  font-size: 1.25rem;
}
.view-toggle {
  background: #f5faff;
  padding: 5px;
  border-radius: 24px;
  display: flex;
  gap: 6px;
}
.view-toggle button {
  padding: 7px 22px;
  border: none;
  background: transparent;
  border-radius: 18px;
  cursor: pointer;
  transition: all 0.3s;
  color: #009be5;
  font-size: 0.98rem;
  font-weight: 500;
}
.view-toggle button.active {
  background: #009be5;
  color: white;
}

.apps-container {
  display: grid;
  gap: 21px;
}
.apps-container.grid {
  grid-template-columns: repeat(auto-fill, minmax(295px, 1fr));
}
.apps-container.list {
  grid-template-columns: 1fr;
}

.app-card {
  background: white;
  border-radius: 13px;
  padding: 19px 13px;
  box-shadow: 0 4px 18px rgba(0, 163, 221, 0.10);
  border: 2px solid #bce9fc;
  transition: box-shadow 0.17s;
  display: flex;
  gap: 18px;
  align-items: center;
}
.apps-container.grid .app-card {
  flex-direction: column;
  text-align: center;
}
.app-card:hover {
  box-shadow: 0 8px 27px #009be522;
}
.app-icon-container {
  position: relative;
}
.app-icon {
  width: 54px;
  height: 54px;
  border-radius: 11px;
  object-fit: cover;
  border: 2px solid #00a7f7;
}
.app-status {
  position: absolute;
  top: -7px;
  right: -7px;
  background: #4cc16e;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.app-content {
  flex: 1;
}
.apps-container.grid .app-content {
  width: 100%;
}
.app-name {
  font-size: 1.12rem;
  color: #0082c9;
  margin-bottom: 8px;
  font-weight: 600;
}
.app-url {
  color: #555;
  font-size: 0.93rem;
  margin-bottom: 13px;
}
.app-actions {
  display: flex;
  gap: 10px;
  align-items: center;
  justify-content: center;
}
.btn-launch {
  background: #009be5;
  color: white;
  border: none;
  padding: 7px 17px;
  border-radius: 18px;
  cursor: pointer;
  font-size: 0.98rem;
  transition: 0.21s;
  font-weight: 500;
}
.btn-launch:hover {
  background: #0082c9;
  transform: scale(1.07);
}
.btn-edit, .btn-delete {
  background: #f5faff;
  border: none;
  padding: 7px 10px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.22s ease;
}
.btn-edit:hover {
  background: #ffe3b6;
}
.btn-delete:hover {
  background: #ffd3d3;
}

.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: #0007;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1001;
  backdrop-filter: blur(5px);
}
.modal-dialog {
  background: white;
  border-radius: 17px;
  width: 94vw;
  max-width: 470px;
  box-shadow: 0 14px 48px rgba(0, 0, 0, 0.19);
  overflow: hidden;
}
.modal-header {
  background: #0082c9;
  color: white;
  padding: 22px 30px 18px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.modal-header h2 {
  font-size: 1.15rem;
  font-weight: 600;
}
.close-btn {
  background: rgba(255,255,255,0.18);
  color: white;
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  font-size: 1.52rem;
  cursor: pointer;
  transition: 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}
.close-btn:hover {
  background: #daeefd;
  color: #0082c9;
}
.modal-form {
  padding: 26px 30px 30px 30px;
}
.form-group {
  margin-bottom: 18px;
}
.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #009be5;
}
.form-input {
  width: 100%;
  padding: 11px 14px;
  border: 2px solid #e0e0e0;
  border-radius: 9px;
  font-size: 1rem;
  margin-bottom: 6px;
  transition: border 0.19s;
}
.form-input:focus {
  outline: none;
  border-color: #00a7f7;
  box-shadow: 0 0 0 2px #00a7f733;
}
.file-input-wrapper {
  position: relative;
}
.file-input {
  position: absolute;
  opacity: 0;
  width: 100%;
  height: 100%;
  cursor: pointer;
  left: 0;
  top: 0;
}
.file-label {
  display: inline-block;
  width: 100%;
  padding: 12px 12px;
  background: #f5faff;
  border: 2px dashed #00a7f7;
  border-radius: 8px;
  cursor: pointer;
  text-align: center;
  font-size: 1rem;
  color: #009be5;
}
.file-label:hover {
  background: #e3f9ff;
  border-color: #009be5;
}
.icon-preview {
  margin-top: 13px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 7px;
  background: #f8fafd;
  border-radius: 7px;
}
.icon-preview img {
  width: 33px;
  height: 33px;
  border-radius: 9px;
  object-fit: cover;
}
.modal-actions {
  display: flex;
  gap: 13px;
  justify-content: flex-end;
}
.btn-cancel {
  padding: 10px 19px;
  border: 2px solid #bce9fc;
  background: white;
  color: #0082c9;
  border-radius: 21px;
  cursor: pointer;
  font-size: 1rem;
  transition: 0.19s;
}
.btn-cancel:hover {
  background: #e3f9ff;
  border-color: #009be5;
}
.btn-save {
  padding: 10px 23px;
  background: #009be5;
  color: white;
  border: none;
  border-radius: 21px;
  cursor: pointer;
  font-size: 1rem;
  transition: 0.19s;
  font-weight: 600;
}
.btn-save:hover {
  background: #0082c9;
  transform: scale(1.05);
}
.preview-dialog {
  background: white;
  border-radius: 18px;
  width: 96vw;
  max-width: 940px;
  height: 82vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.22);
}
.preview-header {
  background: #0082c9;
  color: white;
  padding: 18px 27px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.preview-controls {
  display: flex;
  gap: 11px;
  align-items: center;
}
.btn-external {
  background: rgba(255,255,255,0.14);
  color: white;
  border: 1px solid rgba(255,255,255,0.19);
  padding: 8px 15px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.93rem;
  transition: 0.18s;
}
.btn-external:hover {
  background: #e3f9ff;
  color: #0082c9;
}
.preview-content {
  flex: 1;
  position: relative;
}
.preview-frame {
  width: 100%;
  height: 100%;
  border: none;
}

@media (max-width: 800px) {
  .launcher-container { border-radius: 7px; }
  .header { padding: 21px 10px 17px 10px; }
  .header h1 { font-size: 1.37rem; }
  .section-header { flex-direction: column; gap: 10px; }
  .apps-section { padding: 13px; }
  .modal-dialog { width: 99vw; }
  .preview-dialog { width: 99vw; }
}
</style>
