<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zhm6n4tgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zhm6n4tgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:audio-waveform" /></template>
