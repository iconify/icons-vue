<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wwa6rvbsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wwa6rvbsz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-axis-3d" /></template>
