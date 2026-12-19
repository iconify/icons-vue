<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hy4d8zmtf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hy4d8zmtf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:text" /></template>
