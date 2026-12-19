<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5s_qc4du.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5s_qc4du"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:bag" /></template>
