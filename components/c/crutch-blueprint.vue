<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/l/lh7kn7bkc.css';
import '../../css/e/e1c43v1yu.css';
import '../../css/i/i4auybbai.css';
import '../../css/w/wkkclytou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="lh7kn7bkc wm-deco"/><path class="e1c43v1yu wm-deco"/><path class="i4auybbai wm-deco"/><path class="wkkclytou wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:crutch-blueprint" /></template>
