<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r3qy-dv9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r3qy-dv9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-dashed-branch-down" /></template>
