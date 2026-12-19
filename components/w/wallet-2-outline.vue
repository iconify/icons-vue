<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lk6c1cc5t.css';
import '../../css/k/kv1bw57od.css';
import '../../css/o/o8q84llhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lk6c1cc5t"/><path class="kv1bw57od"/><path class="o8q84llhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-2-outline" /></template>
