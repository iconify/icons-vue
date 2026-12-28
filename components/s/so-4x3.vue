<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qbel1qb-p.css';
import '../../css/g/g2tkcgboe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="qbel1qb-p"/><path class="g2tkcgboe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:so-4x3" /></template>
