<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dv_s_ycxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dv_s_ycxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:vrr" /></template>
