<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1riu1b_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1riu1b_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:angle-imum-coeli" /></template>
