<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tdt-2cbyx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tdt-2cbyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-ipo" /></template>
