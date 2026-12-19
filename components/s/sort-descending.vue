<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ysa3x0bjm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ysa3x0bjm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-descending" /></template>
