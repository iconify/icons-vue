<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/f/fxgt72b1w.css';
import '../../css/x/xbpobiblg.css';
import '../../css/e/ex02seboz.css';
import '../../css/z/zug7d7c9c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="fxgt72b1w"/><path class="xbpobiblg"/></g><path class="ex02seboz"/><path class="zug7d7c9c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-octagon-duotone" /></template>
