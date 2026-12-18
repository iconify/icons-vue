<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hc4ljccac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hc4ljccac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-solid" /></template>
