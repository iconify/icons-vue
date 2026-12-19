<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-sdq18ay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n-sdq18ay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apply-variable" /></template>
