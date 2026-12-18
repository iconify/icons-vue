<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osi_k__za.css';
import '../../css/h/h9be41bds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="osi_k__za"/><path class="h9be41bds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notion-duo-solid" /></template>
