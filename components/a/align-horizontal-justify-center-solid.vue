<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k534iwtgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k534iwtgp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:align-horizontal-justify-center-solid" /></template>
