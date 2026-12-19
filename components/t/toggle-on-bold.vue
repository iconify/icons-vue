<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lnewa3e3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lnewa3e3h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:toggle-on-bold" /></template>
