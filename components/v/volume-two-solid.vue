<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q7f2s_bfv.css';
import '../../css/z/z_-rt32ak.css';
import '../../css/i/i59y_8zxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q7f2s_bfv"/><path class="z_-rt32ak"/><path class="i59y_8zxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:volume-two-solid" /></template>
