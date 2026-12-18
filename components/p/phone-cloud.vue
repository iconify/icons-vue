<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmwqzpogu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmwqzpogu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-cloud" /></template>
