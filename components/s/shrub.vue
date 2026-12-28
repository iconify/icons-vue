<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sante91hc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sante91hc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:shrub" /></template>
