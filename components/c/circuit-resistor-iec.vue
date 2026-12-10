<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j27p9fbfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j27p9fbfz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-resistor-iec" /></template>
