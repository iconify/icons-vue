<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h-bozac-i.css';
import '../../css/q/qr4ochb5c.css';
import '../../css/i/ihk16bb8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h-bozac-i"/><path class="qr4ochb5c wm-s"/><path class="ihk16bb8f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:droplet-off-duo" /></template>
