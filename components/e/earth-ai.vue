<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/poam3otzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="poam3otzi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-ai" /></template>
