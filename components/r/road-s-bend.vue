<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/slwi2fbys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="slwi2fbys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:road-s-bend" /></template>
