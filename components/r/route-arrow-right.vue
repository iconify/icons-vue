<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tdv21jbsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tdv21jbsa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:route-arrow-right" /></template>
