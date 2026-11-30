<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m0dverb2b.css';
import '../../css/t/t43a4ib3i.css';
import '../../css/p/plth1hj0k.css';
import '../../css/z/zybis2bck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m0dverb2b"/><path class="t43a4ib3i"/><path class="plth1hj0k"/><path class="t43a4ib3i"/><path class="zybis2bck"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stamp-duotone" /></template>
