<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sxartoboc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sxartoboc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:volume-off" /></template>
