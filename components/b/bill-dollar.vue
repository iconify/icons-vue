<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vd41c_hzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vd41c_hzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bill-dollar" /></template>
