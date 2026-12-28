<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vss676bmw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vss676bmw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-horizontal-distribute-center" /></template>
