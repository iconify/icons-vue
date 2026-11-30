<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tv7c4ltuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tv7c4ltuy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:audio-waveform" /></template>
