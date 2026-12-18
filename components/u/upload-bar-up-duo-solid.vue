<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j2fwloyuv.css';
import '../../css/w/wrcck2n3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j2fwloyuv"/><path class="wrcck2n3f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-bar-up-duo-solid" /></template>
