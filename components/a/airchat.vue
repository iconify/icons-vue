<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi12bsetm.css';
import '../../css/b/bluvd3bvu.css';
import '../../css/y/yw8uu6bvy.css';
import '../../css/y/yqy5fvb3e.css';
import '../../css/l/ljymfbb9n.css';
import '../../css/o/o4l647jnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":228,"height":50};
const content = `<g class="bi12bsetm"><path class="bluvd3bvu"/><path class="yw8uu6bvy"/><path class="yqy5fvb3e"/><path class="ljymfbb9n"/><path class="o4l647jnf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:airchat" /></template>
