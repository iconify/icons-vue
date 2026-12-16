<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ubb07-rws.css';
import '../../css/h/hq83ch-ge.css';
import '../../css/n/n57sutfqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ubb07-rws wm-k"/><path class="hq83ch-ge wm-k"/><path class="n57sutfqg wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:peacock-feather-solid" /></template>
