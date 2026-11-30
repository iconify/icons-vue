<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vybouiput.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/z/zan-rvb0w.css';
import '../../css/b/b8-dkwo4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vybouiput"/><path class="boz1ay-3b"/><path class="zan-rvb0w"/><path class="b8-dkwo4t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-music" /></template>
