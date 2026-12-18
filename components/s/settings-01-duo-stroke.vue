<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0xwi_tfl.css';
import '../../css/g/ggah5onun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0xwi_tfl"/><path class="ggah5onun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:settings-01-duo-stroke" /></template>
