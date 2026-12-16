<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/aq9n6yt4u.css';
import '../../css/t/tj6200ble.css';
import '../../css/r/re3i6eb8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aq9n6yt4u wm-k"/><path class="tj6200ble wm-k"/><path class="re3i6eb8r wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:nutcracker-solid" /></template>
