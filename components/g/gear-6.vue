<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tv5_74bne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tv5_74bne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-6" /></template>
