<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn-ak-b4t.css';
import '../../css/n/nldrosbfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xn-ak-b4t"/><path class="nldrosbfq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-rain-contrast" /></template>
