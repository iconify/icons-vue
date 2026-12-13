<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mr42o1bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mr42o1bsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:house-alert-solid" /></template>
