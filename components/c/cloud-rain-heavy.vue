<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fg6fvt2tr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fg6fvt2tr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cloud-rain-heavy" /></template>
