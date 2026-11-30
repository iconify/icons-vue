<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/malhx3e2s.css';
import '../../css/g/gdiuabcdn.css';
import '../../css/j/jq4w3cc3j.css';
import '../../css/b/boz1ay-3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="malhx3e2s"/><path class="gdiuabcdn"/><path class="jq4w3cc3j"/><path class="boz1ay-3b"/><path class="gdiuabcdn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-heart-duotone" /></template>
