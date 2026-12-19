<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abb0obb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abb0obb5g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drop-shadow-down-right" /></template>
