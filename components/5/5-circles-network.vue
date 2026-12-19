<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tr7qldk4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tr7qldk4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:5-circles-network" /></template>
