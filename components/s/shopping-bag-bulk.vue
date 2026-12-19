<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pkl8h4b4r.css';
import '../../css/w/wtfbqjare.css';
import '../../css/m/mzyfti5kn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pkl8h4b4r"/><path class="wtfbqjare"/><path class="mzyfti5kn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shopping-bag-bulk" /></template>
