<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwf3jjbap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lwf3jjbap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-lock" /></template>
