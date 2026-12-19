<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vdd7etb6x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vdd7etb6x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:credit-card" /></template>
