<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fetjonh-p.css';
import '../../css/c/cxhpglb_b.css';
import '../../css/l/l7jqx6b_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fetjonh-p"/><path class="cxhpglb_b"/><path class="l7jqx6b_e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:headphones-duo-solid" /></template>
