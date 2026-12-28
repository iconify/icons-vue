<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/ma4_x_ipl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ma4_x_ipl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:screwdriver" /></template>
