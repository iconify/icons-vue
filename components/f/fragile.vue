<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hm2nu1bmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hm2nu1bmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:fragile" /></template>
