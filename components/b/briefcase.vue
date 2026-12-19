<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osnood6iy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osnood6iy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:briefcase" /></template>
