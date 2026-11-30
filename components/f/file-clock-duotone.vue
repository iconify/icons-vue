<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z7e3lu25i.css';
import '../../css/v/vvsacmbvm.css';
import '../../css/h/h7el7udao.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/i/igj-0uv5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z7e3lu25i"/><path class="vvsacmbvm"/><path class="h7el7udao"/><path class="boz1ay-3b"/><path class="igj-0uv5z"/><path class="vvsacmbvm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-clock-duotone" /></template>
