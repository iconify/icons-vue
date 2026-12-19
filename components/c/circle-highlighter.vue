<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yctyqmbkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yctyqmbkt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-highlighter" /></template>
