<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wky2ehynp.css';
import '../../css/b/beene2b4z.css';
import '../../css/i/icz10ikhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wky2ehynp"/><path class="beene2b4z"/><path class="icz10ikhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-bulk" /></template>
