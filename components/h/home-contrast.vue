<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iy_s_j3qp.css';
import '../../css/w/wt-2011-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iy_s_j3qp"/><path class="wt-2011-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-contrast" /></template>
