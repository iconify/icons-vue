<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/g/g7etc1nyd.css';
import '../../css/n/n-gb79b9i.css';
import '../../css/l/l9nc7mizg.css';
import '../../css/w/wzbtc512b.css';
import '../../css/r/ry8v7ffhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGCFaUgdav" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="g7etc1nyd"/></mask><g mask="url(#SVGCFaUgdav)"><path class="n-gb79b9i"/><path class="l9nc7mizg"/><path class="wzbtc512b"/></g><path class="ry8v7ffhn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-gauge-filled" /></template>
