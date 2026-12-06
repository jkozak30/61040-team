<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { closeDialog } from "../dialog-motion.ts";
import { loadYouTube, parseVideoId, type YouTubePlayer } from "../youtube-player.ts";

const props = defineProps<{ save: (videoId: string, previewTitle?: string) => Promise<void>; canStartLive?: boolean; startLive?: () => Promise<void> }>();
const emit = defineEmits<{ close: [] }>();
const dialog = ref<HTMLDialogElement>();
const videoInput = ref("");
const candidateId = ref<string>();
const previewHost = ref<HTMLElement>();
const previewPlayed = ref(false);
const previewError = ref("");
const error = ref("");
const saving = ref(false);
const added = ref(false);
const stage = computed(() => added.value ? "added" : candidateId.value ? "preview" : "input");
const stepBody = ref<HTMLElement>();
function focusStep() {
  void nextTick(() => stepBody.value?.querySelector<HTMLElement>("input, button:not(:disabled)")?.focus());
}
function addAnother() {
  added.value = false;
  videoInput.value = "";
  error.value = "";
  clearPreview();
}
async function beginLive() {
  if (saving.value || !props.canStartLive || !props.startLive) return;
  saving.value = true;
  error.value = "";
  try { await props.startLive(); await dismiss(); }
  catch { error.value = "Could not start the live watch. Please try again or choose Done."; }
  finally { saving.value = false; }
}
let previewPlayer: YouTubePlayer | undefined;
let previewGeneration = 0;

function previewVideo() {
  const id = parseVideoId(videoInput.value);
  error.value = "";
  if (!id) {
    error.value = "Enter a YouTube link or an 11-character video ID.";
    return;
  }
  candidateId.value = id;
}

function clearPreview() {
  candidateId.value = undefined;
  previewPlayed.value = false;
  previewError.value = "";
}

watch([candidateId, previewHost], async ([id, host]) => {
  const generation = ++previewGeneration;
  previewPlayer?.destroy();
  previewPlayer = undefined;
  previewPlayed.value = false;
  previewError.value = "";
  if (!id || !host) return;

  try {
    const youtube = await loadYouTube();
    if (generation !== previewGeneration) return;
    const element = document.createElement("div");
    host.replaceChildren(element);
    previewPlayer = new youtube.Player(element, {
      videoId: id,
      playerVars: { controls: 0, disablekb: 1, playsinline: 1, origin: window.location.origin },
      events: {
        onReady: () => {},
        onStateChange: ({ data }) => {
          if (generation === previewGeneration && data === 1 && !previewError.value) {
            previewPlayed.value = true;
          }
        },
        onError: () => {
          if (generation !== previewGeneration) return;
          previewPlayed.value = false;
          previewError.value = "This video could not play in the embedded player.";
        },
        onAutoplayBlocked: () => {},
      },
    });
  } catch {
    if (generation === previewGeneration) previewError.value = "Could not load the YouTube preview.";
  }
}, { flush: "post" });

async function addVideo() {
  if (!candidateId.value || !previewPlayed.value || previewError.value || saving.value) return;
  saving.value = true;
  error.value = "";
  try {
    await props.save(candidateId.value, previewPlayer?.getVideoData?.()?.title?.trim().slice(0, 200));
    added.value = true;
    clearPreview();
  } catch {
    error.value = "Could not add the video. Check that you still own this room and try again.";
  } finally {
    saving.value = false;
  }
}

async function dismiss() {
  if (await closeDialog(dialog.value)) emit("close");
}

onMounted(() => dialog.value?.showModal());
onBeforeUnmount(() => {
  previewGeneration++;
  previewPlayer?.destroy();
});
</script>

<template>
  <dialog ref="dialog" class="add-video-dialog watch-dialog" aria-labelledby="add-video-heading" @cancel.prevent="!saving && dismiss()">
    <h2 id="add-video-heading" class="watch-dialog-title">{{ added ? 'Video added' : 'Add video' }}</h2>
    <div ref="stepBody" class="watch-dialog-body">
      <Transition name="video-step" mode="out-in" @after-enter="focusStep">
        <form v-if="stage === 'input'" key="input" @submit.prevent="previewVideo">
          <label>YouTube link or video ID <input v-model="videoInput" required /></label>
          <div class="watch-dialog-actions">
            <button type="button" :disabled="saving" @click="dismiss()">Cancel</button>
            <button class="gradient-button" type="submit">Preview video</button>
          </div>
        </form>
        <div v-else-if="stage === 'preview'" key="preview">
          <p>Play the preview to check it before adding it.</p>
          <div ref="previewHost" class="preview" />
          <p v-if="previewError" role="alert">{{ previewError }}</p>
          <div class="watch-dialog-actions">
            <button type="button" :disabled="saving" @click="dismiss()">Cancel</button>
            <button type="button" :disabled="saving" @click="clearPreview">Choose another</button>
            <button type="button" :class="{ 'gradient-button': previewPlayed && !previewError }"
              :disabled="saving || !previewPlayed || !!previewError" @click="addVideo">{{ saving ? 'Adding…' : 'Add video' }}</button>
          </div>
        </div>
        <div v-else key="added" class="video-added">
          <p role="status">Your video has been added to the room.</p>
          <div class="watch-dialog-actions">
            <button type="button" :disabled="saving" @click="addAnother">Add another video</button>
            <button v-if="canStartLive && startLive" class="gradient-button" type="button" :disabled="saving" @click="beginLive">{{ saving ? 'Starting…' : 'Start live watch' }}</button>
            <button type="button" :disabled="saving" @click="dismiss()">Done</button>
          </div>
        </div>
      </Transition>
      <p v-if="error" role="alert">{{ error }}</p>
    </div>
  </dialog>
</template>

<style scoped>
form, label { display: grid; gap: 0.5rem; }
.preview { aspect-ratio: 16 / 9; background: #141414; margin-bottom: 0.75rem; }
.preview :deep(iframe) { width: 100%; height: 100%; border: 0; }
.video-step-enter-active, .video-step-leave-active { transition: opacity 140ms ease, transform 140ms ease; }
.video-step-enter-from, .video-step-leave-to { opacity: 0; transform: translateY(4px); }
@media (prefers-reduced-motion: reduce) { .video-step-enter-active, .video-step-leave-active { transition: none; } }
</style>
