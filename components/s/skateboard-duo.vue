<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gkjv-2brq.css';
import '../../css/n/nh_zwpf9b.css';
import '../../css/i/isytf8tgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gkjv-2brq wm-a"/><path class="nh_zwpf9b"/><path class="isytf8tgh wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:skateboard-duo" /></template>
