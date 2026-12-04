<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmh1x_b_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmh1x_b_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-j-solid" /></template>
