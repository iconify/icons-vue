<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oios05wsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oios05wsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-circle-solid" /></template>
