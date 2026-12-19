<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hjzz2lbpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hjzz2lbpy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:more-text-style" /></template>
