<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/icz10ikhc.css';
import '../../css/f/fxan3yb2k.css';
import '../../css/b/beene2b4z.css';
import '../../css/z/z20ml-37l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="icz10ikhc"/><path class="fxan3yb2k"/><path class="beene2b4z"/><path class="z20ml-37l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-remove-bulk" /></template>
