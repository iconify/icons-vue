<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pz836ibuu.css';
import '../../css/w/wcxfyobvr.css';
import '../../css/d/d6c7fgbua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pz836ibuu"/><path class="wcxfyobvr"/><path class="d6c7fgbua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:music-beam-note-duo-stroke" /></template>
