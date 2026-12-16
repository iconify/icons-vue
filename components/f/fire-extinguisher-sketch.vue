<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kjhck5q4a.css';
import '../../css/o/o6-jq8tqt.css';
import '../../css/w/wcvzeo_9l.css';
import '../../css/y/y6nm91bkl.css';
import '../../css/e/e_duf0e6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kjhck5q4a"/><path class="o6-jq8tqt wm-k"/><path class="wcvzeo_9l wm-a"/><path class="wm-k y6nm91bkl"/><path class="e_duf0e6y wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fire-extinguisher-sketch" /></template>
