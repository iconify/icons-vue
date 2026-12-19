<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-o5k_dxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-o5k_dxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sparkle-off-solid" /></template>
