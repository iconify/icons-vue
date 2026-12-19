<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yd1i3jb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yd1i3jb6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-diamond-connect-vert" /></template>
