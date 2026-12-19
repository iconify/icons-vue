<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_olh61qg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_olh61qg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-down-left" /></template>
