<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d-14s260m.css';
import '../../css/m/mwfiol2dj.css';
import '../../css/z/zs3id2b8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d-14s260m"/><path class="mwfiol2dj"/><path class="d-14s260m"/><path class="zs3id2b8k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gallery-horizontal-duotone" /></template>
