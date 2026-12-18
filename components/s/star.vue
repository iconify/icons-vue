<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t6d7ptsal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t6d7ptsal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:star" /></template>
