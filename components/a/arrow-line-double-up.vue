<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjq4eabnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mjq4eabnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-double-up" /></template>
