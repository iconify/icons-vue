<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d_9fjg01t.css';
import '../../css/p/p8uoj-3ty.css';
import '../../css/r/rdhspmbwj.css';
import '../../css/m/mwot7rcng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d_9fjg01t wm-k"/><circle class="p8uoj-3ty"/><path class="rdhspmbwj wm-k"/><path class="mwot7rcng wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:squirrel" /></template>
