<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/ssg8ofbfu.css';
import '../../css/r/rgd0vei8e.css';
import '../../css/l/ldn04ybda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ssg8ofbfu"/><rect class="rgd0vei8e"/><path class="ldn04ybda"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shape-tool" /></template>
