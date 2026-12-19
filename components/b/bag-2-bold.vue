<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/ji_ipccjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ji_ipccjn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bag-2-bold" /></template>
