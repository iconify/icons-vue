<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/my8clyb3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="my8clyb3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:undo-bold" /></template>
