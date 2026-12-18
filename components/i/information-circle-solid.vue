<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sale9zhrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sale9zhrr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:information-circle-solid" /></template>
