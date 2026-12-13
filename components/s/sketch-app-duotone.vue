<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/ma-xjbbmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ma-xjbbmu primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sketch-app-duotone" /></template>
