<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/azr2d9v4v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="azr2d9v4v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-branch-down" /></template>
