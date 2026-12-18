<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g5fyxptrp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g5fyxptrp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-broken-solid" /></template>
