<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gqw3n3b-d.css';
import '../../css/y/ypczafbgn.css';
import '../../css/p/pqxjsqbre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gqw3n3b-d"/><path class="ypczafbgn"/><path class="pqxjsqbre"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3dcube-bulk" /></template>
