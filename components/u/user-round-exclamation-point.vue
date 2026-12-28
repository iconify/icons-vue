<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n172kyxmp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n172kyxmp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-exclamation-point" /></template>
