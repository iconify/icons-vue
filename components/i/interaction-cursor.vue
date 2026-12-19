<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dvm3rxbta.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dvm3rxbta"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:interaction-cursor" /></template>
