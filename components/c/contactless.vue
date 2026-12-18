<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo-w2lb3n.css';
import '../../css/f/f2inf8bah.css';
import '../../css/d/dfbssmbfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo-w2lb3n"/><path class="f2inf8bah"/><path class="dfbssmbfv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:contactless" /></template>
