<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2oe8sb1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2oe8sb1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-from-axis-dashed-vertical" /></template>
