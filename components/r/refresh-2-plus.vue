<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf49z2b_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vf49z2b_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-2-plus" /></template>
