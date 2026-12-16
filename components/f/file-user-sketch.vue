<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/e08v-zbcy.css';
import '../../css/g/g20grjb1d.css';
import '../../css/d/d9aa63bvl.css';
import '../../css/u/uq-kb3bok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="e08v-zbcy"/><path class="g20grjb1d wm-a"/><path class="d9aa63bvl wm-k"/><path class="uq-kb3bok wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-user-sketch" /></template>
