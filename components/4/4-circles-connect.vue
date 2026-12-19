<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vjnk_0b3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vjnk_0b3o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-connect" /></template>
