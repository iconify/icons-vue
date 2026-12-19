<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tkjmr3bog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tkjmr3bog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-lightning-2" /></template>
