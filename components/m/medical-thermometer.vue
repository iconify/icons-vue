<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkdtr7b_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkdtr7b_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-thermometer" /></template>
