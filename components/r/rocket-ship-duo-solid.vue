<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5e-p_2ux.css';
import '../../css/i/imf2q4bjc.css';
import '../../css/v/vec_4o22e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k5e-p_2ux"/><path class="imf2q4bjc"/><path class="vec_4o22e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:rocket-ship-duo-solid" /></template>
