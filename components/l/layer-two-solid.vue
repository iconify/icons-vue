<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kes5xqbrn.css';
import '../../css/r/red7x1_2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kes5xqbrn"/><path class="red7x1_2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-two-solid" /></template>
