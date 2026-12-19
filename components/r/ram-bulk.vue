<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bi6xzac7w.css';
import '../../css/n/njepqe4qr.css';
import '../../css/s/s06rdfphz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bi6xzac7w"/><path class="njepqe4qr"/><path class="s06rdfphz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ram-bulk" /></template>
