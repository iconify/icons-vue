<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/uibf-ib8z.css';
import '../../css/a/abmo1xb9m.css';
import '../../css/l/ll4a8obaj.css';
import '../../css/q/q2nddvb4y.css';
import '../../css/u/uv8u97b6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="uibf-ib8z wm-k"/><path class="abmo1xb9m wm-a"/><path class="ll4a8obaj wm-shadow"/><path class="q2nddvb4y wm-k"/><path class="uv8u97b6h wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-input-engrave" /></template>
