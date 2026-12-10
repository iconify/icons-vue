<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zh_eqkg2c.css';
import '../../css/l/lib832b4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="zh_eqkg2c"/><path class="lib832b4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kiosk-satellite-light" /></template>
