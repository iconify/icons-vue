<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tuznljlxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tuznljlxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gamepad-directional" /></template>
