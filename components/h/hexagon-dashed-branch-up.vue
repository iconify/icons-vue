<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mw8vkk3lr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mw8vkk3lr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-dashed-branch-up" /></template>
