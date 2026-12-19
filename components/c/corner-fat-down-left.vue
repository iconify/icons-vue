<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qjl0-e3_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qjl0-e3_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-down-left" /></template>
