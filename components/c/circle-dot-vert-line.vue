<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ems9mb6bu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ems9mb6bu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-vert-line" /></template>
