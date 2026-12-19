<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t7i7_pbau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t7i7_pbau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-dollar" /></template>
