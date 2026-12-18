<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/enu3bn16u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="enu3bn16u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:star-plus" /></template>
