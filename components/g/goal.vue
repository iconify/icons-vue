<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o2wi-49tr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o2wi-49tr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:goal" /></template>
