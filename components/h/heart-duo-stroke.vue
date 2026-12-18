<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s1l1u5big.css';
import '../../css/w/wxb7t2bdm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s1l1u5big"/><path class="wxb7t2bdm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:heart-duo-stroke" /></template>
