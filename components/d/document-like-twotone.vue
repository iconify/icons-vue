<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3n6zudtz.css';
import '../../css/b/bpni2ysen.css';
import '../../css/j/j2afv0vtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3n6zudtz"/><path class="bpni2ysen"/><path class="j2afv0vtl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-like-twotone" /></template>
