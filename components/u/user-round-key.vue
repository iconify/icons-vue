<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tda30lvxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tda30lvxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-key" /></template>
