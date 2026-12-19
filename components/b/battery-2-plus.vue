<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mz11lmsco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mz11lmsco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-plus" /></template>
