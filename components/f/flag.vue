<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ygau3ub6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ygau3ub6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:flag" /></template>
