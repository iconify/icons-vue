<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qt7dz0ouf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qt7dz0ouf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-3" /></template>
