<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ez7qihu8t.css';
import '../../css/y/y5syv9din.css';
import '../../css/o/oaylbpb2i.css';
import '../../css/f/fi_j6h08t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ez7qihu8t"/><path class="wm-shadow y5syv9din"/><path class="oaylbpb2i"/><path class="fi_j6h08t wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-dancing-engrave" /></template>
