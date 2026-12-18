<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gjywe6bpc.css';
import '../../css/v/vbe6mv74m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gjywe6bpc"/><path class="vbe6mv74m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-one-contrast" /></template>
