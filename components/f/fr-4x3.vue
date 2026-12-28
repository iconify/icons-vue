<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0_lhxy3o.css';
import '../../css/y/yffit0brs.css';
import '../../css/b/b1-ybdbrq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="v0_lhxy3o"/><path class="yffit0brs"/><path class="b1-ybdbrq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:fr-4x3" /></template>
