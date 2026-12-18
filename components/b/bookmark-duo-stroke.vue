<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_ccy9btj.css';
import '../../css/r/r_3ginenc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_ccy9btj"/><path class="r_3ginenc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bookmark-duo-stroke" /></template>
