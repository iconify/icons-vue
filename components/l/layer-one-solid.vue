<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tb2nuqkfk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tb2nuqkfk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-one-solid" /></template>
