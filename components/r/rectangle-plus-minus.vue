<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tk8pfmb-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tk8pfmb-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-plus-minus" /></template>
