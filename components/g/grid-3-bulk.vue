<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/nan8a4b2o.css';
import '../../css/t/tg5njgmdr.css';
import '../../css/l/l5wqh3bzp.css';
import '../../css/g/g21ybisyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nan8a4b2o"/><path class="tg5njgmdr"/><path class="l5wqh3bzp"/><path class="g21ybisyf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-3-bulk" /></template>
