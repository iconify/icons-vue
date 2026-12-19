<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_0s1_b_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_0s1_b_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-plus-corner" /></template>
