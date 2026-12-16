<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/g/g9z4r1qvk.css';
import '../../css/c/co2ohitsa.css';
import '../../css/f/fs5xncbhf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="g9z4r1qvk"/><path class="co2ohitsa"/><path class="fs5xncbhf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:file-box" /></template>
