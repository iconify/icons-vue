<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dle7zgsip.css';
import '../../css/t/tgxfi117d.css';
import '../../css/e/e7fjltb5i.css';
import '../../css/y/yazo7scbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dle7zgsip"/><path class="tgxfi117d"/><path class="e7fjltb5i"/><path class="yazo7scbq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:signpost-filled" /></template>
