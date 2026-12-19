<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/icz10ikhc.css';
import '../../css/g/gusl42k-i.css';
import '../../css/f/fxan3yb2k.css';
import '../../css/b/beene2b4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="icz10ikhc"/><path class="gusl42k-i"/><path class="fxan3yb2k"/><path class="beene2b4z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-favorite-bulk" /></template>
