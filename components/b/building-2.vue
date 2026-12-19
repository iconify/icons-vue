<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-78w24qd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-78w24qd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:building-2" /></template>
