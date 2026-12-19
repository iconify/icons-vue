<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y-uz1db1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y-uz1db1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-circle-arrow-vert" /></template>
