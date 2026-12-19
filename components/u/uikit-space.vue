<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tp_zv1s-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tp_zv1s-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-space" /></template>
