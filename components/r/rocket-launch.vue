<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tc0y0112a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tc0y0112a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rocket-launch" /></template>
