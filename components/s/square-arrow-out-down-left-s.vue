<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uj1ee_zfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uj1ee_zfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-out-down-left-s" /></template>
