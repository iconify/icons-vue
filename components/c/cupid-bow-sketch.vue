<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l7zx4zbpi.css';
import '../../css/b/bwbpdef7g.css';
import '../../css/k/kinup9bkr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l7zx4zbpi wm-k"/><path class="bwbpdef7g wm-k"/><path class="kinup9bkr wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cupid-bow-sketch" /></template>
