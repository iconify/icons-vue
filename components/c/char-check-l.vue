<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/leh3q6vtt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="leh3q6vtt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-check-l" /></template>
