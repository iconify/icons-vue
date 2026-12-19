<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t16s95bxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t16s95bxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-percent" /></template>
