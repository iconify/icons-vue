<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mhtl_6b9y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mhtl_6b9y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:house-bold" /></template>
