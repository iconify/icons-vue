<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w9g1x3btm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w9g1x3btm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:announcement" /></template>
