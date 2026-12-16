<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o4wmfpy-e.css';
import '../../css/c/c5lyhc1an.css';
import '../../css/w/we0b6jb_h.css';
import '../../css/i/ils9q-i1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o4wmfpy-e"/><path class="c5lyhc1an wm-a"/><path class="we0b6jb_h wm-k"/><path class="ils9q-i1r wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-treemap-sketch" /></template>
