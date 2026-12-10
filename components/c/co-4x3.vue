<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv9qcacyl.css';
import '../../css/t/tz3q-tbom.css';
import '../../css/f/fi_400cvl.css';
import '../../css/v/vu4_td0kh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="tz3q-tbom"/><path class="fi_400cvl"/><path class="vu4_td0kh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:co-4x3" /></template>
