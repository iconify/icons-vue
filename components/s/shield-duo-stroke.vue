<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1fvvgbin.css';
import '../../css/l/l3j6icb_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v1fvvgbin"/><path class="l3j6icb_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-duo-stroke" /></template>
