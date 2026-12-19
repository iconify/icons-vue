<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c_7vg249t.css';
import '../../css/d/ds1ie8b9h.css';
import '../../css/a/azytxvbrm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c_7vg249t"/><path class="ds1ie8b9h"/><path class="azytxvbrm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:book-saved-bulk" /></template>
