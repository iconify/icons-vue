<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dr7hrrbqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dr7hrrbqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ping-pong" /></template>
