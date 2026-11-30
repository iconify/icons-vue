<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wyt-sl71g.css';
import '../../css/r/r9h5ojbku.css';
import '../../css/e/e1tklbcky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wyt-sl71g"/><path class="r9h5ojbku"/><path class="e1tklbcky"/><path class="wyt-sl71g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:playing-cards-duotone" /></template>
