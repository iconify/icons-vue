<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uav61m6av.css';
import '../../css/q/qexenccpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="uav61m6av"/><path class="qexenccpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:pk-4x3" /></template>
