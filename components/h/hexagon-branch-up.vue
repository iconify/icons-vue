<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zu5729o1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zu5729o1n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-branch-up" /></template>
