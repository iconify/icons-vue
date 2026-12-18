<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/az215ox3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="az215ox3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lock-alert" /></template>
