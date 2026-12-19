<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/b/b6yfdwusi.css';
import '../../css/z/zv8byg0nn.css';
import '../../css/h/he2dzd4fd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="b6yfdwusi"/><path class="zv8byg0nn"/><path class="he2dzd4fd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wing-wing" /></template>
